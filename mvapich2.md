# MVAPICH2

## GNU compilers

module load compilers/gcc/4.8.4

Create custom install dir

    sudo mkdir -p  /opt/packages/mvapich2/2.0.1_gcc-4.8.4

Get source, build and install as root:

    wget http://mvapich.cse.ohio-state.edu/download/mvapich/mv2/mvapich2-2.0.1.tar.gz
    cd mvapich2-2.0.1
    unset F90
    ./configure --with-pm=no --with-pmi=slurm --with-device=ch3:sock --with-slurm=/opt/slurm/14.11.3 --prefix=/opt/packages/mvapich2/2.0.1_gcc-4.8.4
    make -j 6
    sudo -i
    module load compilers/gcc/4.8.4
    make install
    exit

The option `--with-pmi=slurm` and the path to slurm installation given to the configure script, enable MAVPICH2 compilers to be aware of this scheduler managing the queue. This will allow to run the parallel binaries compiled with them just specifying `srun binary` in the slurm batch jobs. The `srun` command will be aware of the number of cores and extra required stuff defined at the batch script header.

Create module file [/opt/Modules/3.2.10/modulefiles/mpi/mvapich2/2.0.1_gcc-4.8.4](https://github.com/arielzn/modules_hpc_server/blob/master/mpi/mvapich2/2.0.1_gcc-4.8.4)

## Intel compilers

    sudo mkdir /opt/packages/mvapich2/2.0.1_intel2015
    cd mvapich2-2.0.1
    unset F90
    ./configure --with-pm=no --with-pmi=slurm --with-device=ch3:sock --with-slurm=/opt/slurm/14.11.3 --prefix=/opt/packages/mvapich2/2.0.1_intel2015 --enable-sharedlibs=gcc
