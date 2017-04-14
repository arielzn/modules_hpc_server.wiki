Setup of a standalone server to be used for High Performance Computing based on Ubuntu Server 14.04.
The machine is a dual socket motherboard with a 12-core Intel Xeon E5-2695 on each socket, 48 GB of RAM and 2 Nvidia GPUs.

Despite this guide is intended for a machine exclusively used for HPC computing, the guides for setting up Environment Modules (EM) and the ones explaining how to build packages from source handled by EM, can be applied on a personal workstation also. This is very useful for someone developing Parallel applications, as that setup will allow to switch cleanly between different combinations of Compilers/Libraries/Parallel Interfaces, to verify the application behaves properly in different environments.

# Server setup

* [Initial packages install](https://github.com/arielzn/modules_hpc_server/wiki/initial-packages)

* [Environment modules](https://github.com/arielzn/modules_hpc_server/wiki/Environment-modules)

* [Nvidia drivers and Cuda SDK](https://github.com/arielzn/modules_hpc_server/wiki/nvidia-gpu-setup)

* [Slurm job scheduler](https://github.com/arielzn/modules_hpc_server/wiki/slurm)


# Packages built from source

* [GNU compilers](https://github.com/arielzn/modules_hpc_server/wiki/gnu-compilers)

* [Intel compilers and MKL](https://github.com/arielzn/modules_hpc_server/wiki/Intel-compilers-and-MKL)

* [OpenMPI](https://github.com/arielzn/modules_hpc_server/wiki/openmpi)

* [MVAPICH2](https://github.com/arielzn/modules_hpc_server/wiki/mvapich2)

* [FFTW3 library](https://github.com/arielzn/modules_hpc_server/wiki/fftw3)

* [OpenBlas](https://github.com/arielzn/modules_hpc_server/wiki/openblas)

* [GSL library](https://github.com/arielzn/modules_hpc_server/wiki/gsl)

* [GROMACS builds](https://github.com/arielzn/modules_hpc_server/wiki/gromacs)

* [LAMMPS](https://github.com/arielzn/modules_hpc_server/wiki/lammps)

# Usage

### Custom software with environment modules

By following the previous steps, the compilers and different numerical libraries are setup through the `module` command. This allows to easily cherry-pick different versions of a given compiler, library and MPI implementations.

The main options of the module command are:

    module avail               # to list all available modules you can load
    module load moduleName     # to load moduleName into your environment
    module unload moduleName   # to unload moduleName from your environment
    module purge               # to remove all loaded modules
    module list                # to list your currently loaded modules

### SLURM queuing system

To submit jobs

    sbatch script.sh

To check queue status

    squeue

To cancel a job

    scancel jobid

To check the status of every node (only the localhost in this case). 

    sinfo

The last line is the CPUs status as `Allocated / Idle / Other / Total`

### Example scripts to submit jobs

**Batch script for a parallel MPI only job**

For a parallel MPI application built with OpenMPI or MVAPICH2 which were installed as described in the previous section (notice the difference in the binary execution line).

<pre>
#!/bin/bash
#SBATCH --job-name=mpi_job
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=8
## exectuion time days-hours:minutes
#SBATCH --time 7-0:00

### modules required ( the ones used to compile the code)
module load mpi/....
module load libs/....

### launch job

## For OpenMPI compilation
mpirun  /path/to/binary

## For MVAPICH2 compilation
srun  /path/to/binary

</pre>

**Batch script for a serial job**

This one is for any kind of serial job.

<pre>
#!/bin/bash
#SBATCH --job-name=serial_job
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
## exectuion time days-hours:minutes
#SBATCH --time 7-0:00

### modules required ( the ones used to compile the code)
module load compiler/.....

### launch job

/path/to/binary

</pre>