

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

Crate install directory and to avoid doing install as root, we can change temporally installdir ownership as current user:

    sudo mkdir /opt/packages/mvapich2/2.2_intel2015u1                                                                                                                                                                                              
    sudo chown $USER: /opt/packages/mvapich2/2.2_intel2015u1

We load intel compilers to use:

    module load compilers/intel/2015u1

Download source, build and install:

    wget http://mvapich.cse.ohio-state.edu/download/mvapich/mv2/mvapich2-2.2.tar.gz
    tar xf mvapich2-2.2.tar.gz
    cd mvapich2-2.2/
    unset F90
    ./configure --with-pm=no --with-pmi=slurm --with-device=ch3:sock --with-slurm=/opt/slurm/14.11.3 --prefix=/opt/packages/mvapich2/2.2_intel2015u1 --enable-sharedlibs=gcc                                                                       
    make -j 6
    make install
                                                                                                                                                                                                                                              
We change ownership of installdir to root again and set proper permissions:

    sudo chown root: -R /opt/packages/mvapich2/2.2_intel2015u1
    sudo chmod 755 -R /opt/packages/mvapich2/2.2_intel2015u1