# OpenMPI interface

## Build with GNU compilers

    module load compilers/gcc/4.9.2

Install dir

    sudo mkdir -p /opt/packages/openmpi/1.8.4_gcc-4.9.2

Download, build and install:

    wget http://www.open-mpi.org/software/ompi/v1.8/downloads/openmpi-1.8.4.tar.gz
    tar xzf openmpi-1.8.4.tar.gz
    cd openmpi-1.8.4
    ./configure --prefix=/opt/packages/openmpi/1.8.4_gcc-4.9.2 --with-slurm
    make
    make install

Module file [/opt/Modules/3.2.10/modulefiles/mpi/openmpi/1.8.4_gcc-4.9.2](https://github.com/arielzn/modules_hpc_server/blob/master/mpi/openmpi/1.8.4_gcc-4.9.2)

## Build with intel compilers

    module load compilers/intel/2013sp1

Install dir

    sudo mkdir -p /opt/packages/openmpi/1.8.4_intel

Download and build

    wget http://www.open-mpi.org/software/ompi/v1.8/downloads/openmpi-1.8.4.tar.gz
    tar xzf openmpi-1.8.4.tar.gz
    cd openmpi-1.8.4
    ./configure --prefix=/opt/packages/openmpi/1.8.4_intel --with-slurm
    make all

In libtool script has to be added the full path to the intel compilers as shown below:

<pre><code class="Diff">
--- libtool.prev	2015-01-21 16:14:55.063819571 +0100
+++ libtool	2015-01-21 16:11:56.371827433 +0100
@@ -166,3 +166,3 @@
 # A C compiler.
-LTCC="icc -std=gnu99"
+LTCC="/opt/intel/composer_xe_2013_sp1.0.080/bin/intel64/icc -std=gnu99"
 
@@ -307,3 +307,3 @@
 # A language specific compiler.
-CC="icc -std=gnu99"
+CC="/opt/intel/composer_xe_2013_sp1.0.080/bin/intel64/icc -std=gnu99"
 
@@ -10108,3 +10108,3 @@
 # A language specific compiler.
-CC="icpc"
+CC="/opt/intel/composer_xe_2013_sp1.0.080/bin/intel64/icpc"
 
@@ -10257,3 +10257,3 @@
 # A language specific compiler.
-CC="ifort"
+CC="/opt/intel/composer_xe_2013_sp1.0.080/bin/intel64/ifort"
</code></pre>

otherwise during the install process with sudo, intel compilers will not be found. Install:

    sudo make install

Create module file [/opt/Modules/3.2.10/modulefiles/mpi/openmpi/1.8.4_intel2013sp1](https://github.com/arielzn/modules_hpc_server/blob/master/mpi/openmpi/1.8.4_intel2013sp1)