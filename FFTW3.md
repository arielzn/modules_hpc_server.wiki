## Build with avx instrucction set

    module load compilers/gcc/4.8.4

Install dir

    sudo mkdir -p /opt/packages/fftw/3.3.4_gcc-4.8.4

Download source, build the different FP versions (normal,single,long-double) and install:

    wget http://www.fftw.org/fftw-3.3.4.tar.gz
    tar xf fftw-3.3.4.tar.gz
    cd fftw-3.3.4/
    ./configure --prefix=/opt/packages/fftw/3.3.4_gcc-4.8.4   --enable-shared  --enable-avx
    make
    sudo make install

    make clean
    ./configure --prefix=/opt/packages/fftw/3.3.4_gcc-4.8.4   --enable-shared  --enable-single  --enable-avx
    make
    sudo make install

    make clean
    ./configure --prefix=/opt/packages/fftw/3.3.4_gcc-4.8.4   --enable-shared  --enable-long-double
    make
    sudo make install
    make clean

Create the module file to load libraries [/opt/Modules/3.2.10/modulefiles/libs/fftw/3.3.4_gcc-4.8.4](https://github.com/arielzn/modules_hpc_server/blob/master/libs/fftw/3.3.4_gcc-4.8.4)

## Build fftw3 with sse2 instrucction set

Identical steps as before but instead of flag `--enable-avx` must be used  `--enable-sse2`.
Module file [/opt/Modules/3.2.10/modulefiles/libs/fftw/3.3.4-sse2_gcc-4.8.4](https://github.com/arielzn/modules_hpc_server/blob/master/libs/fftw/3.3.4-sse2_gcc-4.8.4)