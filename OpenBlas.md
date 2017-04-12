## Build and install

Create install directory:

    sudo mkdir /opt/packages/openblas/0.2.13_gcc-4.8.4

Load compiler module

    module load compilers/gcc/4.8.4

Download source, build and install:

    wget http://github.com/xianyi/OpenBLAS/tarball/v0.2.13
    tar xf v0.2.13
    cd xianyi-OpenBLAS-aceee4e
    make all BINARY=64 USE_THREAD=0 INTERFACE64=1
    sudo make PREFIX=/opt/packages/openblas/0.2.13_gcc-4.8.4 install

Following steps were required to link GROMACS to Openblas afterwards, this will enable the `-lblas` `-llapack` to link to openblas.

    cd /opt/packages/openblas/0.2.13_gcc-4.8.4/lib
    sudo ln -s libopenblas_sandybridge-r0.2.13.so libblas.so
    sudo ln -s libopenblas_sandybridge-r0.2.13.a libblas.a
    sudo ln -s libopenblas_sandybridge-r0.2.13.so liblapack.so
    sudo ln -s libopenblas_sandybridge-r0.2.13.a liblapack.a

Modulefile to load libs [/opt/Modules/3.2.10/modulefiles/libs/openblas/0.2.13_gcc-4.8.4](https://github.com/arielzn/modules_hpc_server/blob/master/libs/openblas/0.2.13-gcc)