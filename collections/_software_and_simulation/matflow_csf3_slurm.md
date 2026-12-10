---
title: MatFlow 0.6 on the CSF3 (Slurm)
author: Joao Fonseca
toc: true
tags:
  - python
  - matflow
  - damask
  - csf3
  - slurm
published: true
subcollection: MatFlow
---

This page sets up [MatFlow](https://docs.matflow.io) 0.6 with DAMASK on the CSF3, which now uses the Slurm scheduler. Every step was tested in December 2026 with MatFlow 0.6.0a11, ending with the `tension_DAMASK_Al` demo running DAMASK 3.0.2 on 4 cores.

It replaces the older [Installing Matflow](/wiki/software_and_simulation/matflow-new-install), [Quickest Quickstart](/wiki/software_and_simulation/matflow-quickstart-install) and [Using DAMASK on the CSF](/wiki/software_and_simulation/new-damask) pages, which are for MatFlow 0.3 (`matflow-new`) and the old SGE scheduler.

## 1. Move old MatFlow folders out of the way

MatFlow 0.6 keeps its configuration in `~/.matflow`. MatFlow v0 (before 2023) used the same folder, and `matflow-new` used `~/.matflow-new`. If you have used either, move them aside first:

```bash
ls -d ~/.matflow ~/.matflow-new
mv ~/.matflow ~/.matflow.old          # only if it holds an old MatFlow v0 setup (config.yml)
```

An old v0 folder at `~/.matflow` makes every command print `Ignoring malformed legacy record`. `~/.matflow-new` does no harm but is no longer used.

## 2. Create a Python environment and install MatFlow

Load Anaconda only to create the virtual environment. Never run `conda init`.

```bash
module load apps/binapps/anaconda3/2024.10     # Python 3.12
python -m venv ~/.matflow/matflow-env
source ~/.matflow/matflow-env/bin/activate
module purge                                   # Anaconda is not needed from here on
```

MatFlow needs `numpy<2` on Python 3.12, and some packages (formable in particular) upgrade numpy to 2.x when installed on their own. Pin it with a constraints file and pass it to every `pip install`:

```bash
echo "numpy==1.26.4" > ~/.matflow/pip-constraints.txt
pip install -c ~/.matflow/pip-constraints.txt matflow==0.6.0a11 damask damask-parse formable defdap
matflow --version
```

MatFlow 0.6.0a11 and later work with the current DefDAP (1.x). Earlier 0.6 versions need `defdap==0.93.6` for the EBSD demos.

Tested versions: matflow 0.6.0a11, hpcflow 0.5.0, damask 3.1.0, damask-parse 0.6.2, DefDAP 1.3.1, formable 0.1.22, numpy 1.26.4 (Python 3.12.7).

## 3. Configure MatFlow for the CSF3

```bash
matflow config import --remote manchester-CSF3.yaml
```

This sets Slurm as the scheduler and a 30-minute default `--time`. MatFlow picks the partition from the number of cores a task asks for (`serial` for 1, `multicore_small` for 2–40, `multicore` for 41–168), so you do not need to set it. Thirty minutes is too short for many DAMASK runs, so set `--time` in your workflows (step 6).

## 4. Set up the Python environments

```bash
matflow env setup python-all --use-current
```

This writes all of MatFlow's Python environments (`python_env`, `damask_parse_env`, `defdap_env`, `formable_env`, ...) to `~/.matflow/configured_envs.yaml`, pointing at the venv you are in. It does not check that the packages behind each environment are installed: a missing package only shows up when a job fails. Check them now:

```bash
python -c "import damask, damask_parse, defdap, formable; print('ok')"
```

## 5. Set up the DAMASK environment

Add a `damask_env` entry by hand to the end of `~/.matflow/configured_envs.yaml`. `matflow env setup damask` writes a command that does not work on the CSF3.

### Option A: native DAMASK 3.0.2 (group members, recommended)

The Lightform group modules include a native DAMASK 3.0.2 build that runs with the cluster's Open MPI, so it can use several cores. It is only readable by group members.

```yaml
- name: damask_env
  specifiers:
    version: "3.0.2"
  setup: |
    module purge
    module use --append /mnt/eps01-rds/Fonseca-Lightform/shared/software/modulefiles
    module load damask/3.0.2
  executables:
    - label: damask_grid
      instances:
        - parallel_mode:
          command: DAMASK_grid
          num_cores: {start: 1, stop: 1, step: 1}
        - parallel_mode:
          command: mpirun -n $MATFLOW_RUN_NUM_CORES DAMASK_grid
          num_cores: {start: 2, stop: 168, step: 1}
```

The `module purge` matters; see [Common problems](#common-problems).

### Option B: the central container (anyone, 1 core only)

The central module `apps/singularity/damask/3.0.0-alpha` is really DAMASK 3.0.0-alpha6. Its MPI does not work under Slurm, so it runs on 1 core only.

```yaml
- name: damask_env
  specifiers:
    version: 3.0.0-alpha7
  setup: |
    IMG_PATH=/opt/apps/apps/singularity/damask/3.0.0-alpha/damask3.0.0-alpha.simg
  executables:
    - label: damask_grid
      instances:
        - parallel_mode:
          command: singularity exec --cleanenv --bind /scratch,/mnt --env OMP_NUM_THREADS=$MATFLOW_RUN_NUM_THREADS "$IMG_PATH" DAMASK_grid
          num_cores: {start: 1, stop: 1, step: 1}
```

The `3.0.0-alpha7` label is deliberate. MatFlow uses the old DAMASK command line (`--load` and `--geom` only), which this image needs, only when the version is exactly `3.0.0-alpha7`. Any other label gives the newer command line, which the image rejects.

## 6. Run a demo

Submit from a shell with only the venv active. Do not load the Anaconda module.

```bash
source ~/.matflow/matflow-env/bin/activate
matflow demo-workflow copy tension_DAMASK_Al .
```

Edit `tension_DAMASK_Al.yaml` and add a `resources` block to the `simulate_VE_loading_damask` task, so it asks for the version you set up, enough time and (for option A) several cores:

```yaml
  - schema: simulate_VE_loading_damask
    resources:
      any:
        environments:
          damask_env:
            version: "3.0.2"    # or 3.0.0-alpha7 for option B
      main:
        num_cores: 4            # 1 for option B
        scheduler_args:
          directives:
            --time: "01:00:00"
    inputs:
      ...
```

The workflow must name the version even if you configured only one `damask_env`. Then submit:

```bash
matflow go tension_DAMASK_Al.yaml
squeue --me
```

With option A on 4 cores the whole workflow took about 18 minutes from `matflow go`, queueing included (14 minutes of it in DAMASK). With option B on 1 core it took about 35 minutes (tested with an earlier 0.6 alpha).

## Common problems

- **`undefined symbol: h5global_mp_h5p_dataset_create_f_`.** Slurm copies your login shell's environment into each job. If the Anaconda module was loaded when you submitted, its HDF5 library is picked up by DAMASK and it fails. Submit with only the venv active, and keep `module purge` at the start of the DAMASK setup.
- **DAMASK uses only one core.** Only an `mpirun` instance, as in option A, runs DAMASK in parallel. Also, DAMASK splits the model along z, so the number of cores must not exceed the number of cells in z; keeping z a multiple of the core count is safest.
- **The job is killed after 30 minutes.** That is the default `--time` from step 3. Set `--time` in the workflow.
- **numpy 2.x after installing a package.** Reinstall with the constraints file: `pip install -c ~/.matflow/pip-constraints.txt "numpy==1.26.4"`.
- **`'Map' object has no attribute 'phaseArray'`** in an EBSD task. Your MatFlow is older than 0.6.0a11 and needs `defdap==0.93.6`; see step 2.
