
Using upstream 4.6.7 version.

Installation examples in a local user directory. In all the cases we uncompress and create a build directory to compile inside it.

    tar xf gromacs-4.6.7.tar.gz
    mkdir build
    cd build

## GNU compilers
### Cpu only

    module load compilers/gcc/4.8.4
    module load libs/openblas/0.2.13-gcc
    module load mpi/openmpi/1.8.4_gcc-4.8.4
    module load libs/fftw/3.3.4_gcc-4.8.4

    cmake -DGMX_DOUBLE=on -DGMX_GPU=off -DGMX_EXTERNAL_BLAS=on -DGMX_MPI=on -DCMAKE_INSTALL_PREFIX=/home/user/bin/gromacs-4.6.7 ../gromacs-4.6.7
    make -j 8
    make install

### With GPU support

    module load compilers/gcc/4.8.4
    module load libs/openblas/0.2.13-gcc
    module load mpi/openmpi/1.8.4_gcc-4.8.4
    module load libs/fftw/3.3.4_gcc-4.8.4
    module load cuda/6.5

    cmake -DGMX_DOUBLE=off -DGMX_GPU=on -DGMX_EXTERNAL_BLAS=on -DGMX_MPI=on -DCMAKE_INSTALL_PREFIX=/home/user/bin/gromacs-4.6.7_gpu ../gromacs-4.6.7
    make -j 8
    make install

## Intel compilers and MKL

### CPU only

    module load compilers/intel/2013sp1
    module load mpi/openmpi/1.8.4_intel
    module load libs/mkl/11.0.3

    cmake -DGMX_DOUBLE=on -DGMX_GPU=off -DGMX_FFT_LIBRARY=mkl -DGMX_MPI=on -DCMAKE_INSTALL_PREFIX=/home/user/bin/gromacs-4.6.7_intel ../gromacs-4.6.7
    make -j 8
    make install