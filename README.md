![Build Status](https://github.com/lozuponelab/q2-SCNIC/actions/workflows/ci.yml/badge.svg)


> [!IMPORTANT]
> The most up to date version of the q2-SCNIC repo is [here](https://github.com/lozuponelab/q2-SCNIC)!

# q2-SCNIC

A package for accessing the primary methods of [SCNIC](https://www.github.com/lozuponelab/SCNIC) via QIIME2.

# Installation

First, follow the [instructions](https://library.qiime2.org/quickstart/qiime2) to install **QIIME 2 2026.1** using either Conda or Docker and activate the new environment once finished.

Next, install the `fastspar` dependency of SCNIC:

> [!WARNING]
> If you are installing q2-SCNIC and its dependencies (i.e. `fastspar`) on an M-chip Mac there are currently some
> hoops you'll need to jump through! We are actively working on finding a better solution for q2-SCNIC installation 
> but in the meantime, see [**this issue**](https://github.com/lozuponelab/Pair_Programming/issues/32) for detailed instructions on how to get `fastspar` installed!! <br/> <br/> _A note: QIIME 2 versions **greater than 2026.1** are not compatible with q2-SCNIC on M-chip Macs!_

```bash
mamba install -c bioconda -c conda-forge fastspar==1.0.0 
```

OR

```bash
conda install -c bioconda -c conda-forge --override-channels fastspar==1.0.0 
```

Next to install the development version of the plugin:

> [!NOTE]
> `SCNIC` is installed with the plugin below so there's no need to install it separately!

```bash
pip install git+https://github.com/lozuponelab/q2-SCNIC.git
qiime dev refresh-cache
```

Finally to see what functions are available, you can use:

```bash
qiime SCNIC --help
```

## Quick Start Installation

```bash
## activate qiime2 2026.1 conda environment
mamba activate rachis-qiime2-2026.1

#### in qiime2 environment install: ####
## fastspar
mamba install -c bioconda -c conda-forge fastspar==1.0.0 

## development version of q2-SCNIC
pip install git+https://github.com/lozuponelab/q2-SCNIC.git

## update qiime2 env cache
qiime dev refresh-cache

## test for correct plugin install
qiime SCNIC --help
```

# Tutorial

The tutorial for q2-SCNIC can be found [here](https://github.com/lozuponelab/q2-SCNIC/blob/master/community_tutorial.md)
