## Build and install

We will build it with distribution gcc binaries.

Create install directory:

    sudo mkdir /opt/packages/gsl/1.16

Download source, build and install:

    wget http://ftp.rediris.es/mirror/GNU/gnu/gsl/gsl-1.16.tar.gz
    tar xf gsl-1.16.tar.gz
    cd gsl-1.16
    sudo mkdir -p /opt/packages/gsl/1.16
    ./configure --prefix=/opt/packages/gsl/1.16
    make
    sudo make install

Module file (/opt/Modules/3.2.10/modulefiles/libs/gsl/1.16)[https://github.com/arielzn/modules_hpc_server/blob/master/libs/gsl/1.16]