# GNU compilers

## Building custom gcc version and its modulefile

Create custom install dir

    sudo mkdir -p /opt/packages/gcc/4.9.2

dependencies for multilib build

    sudo apt-get install libc6-dev-i386

Get the source, prepare build directory, compile and install

    mkdir 4.9.2
    wget http://mirror.bbln.org/gcc/releases/gcc-4.9.2/gcc-4.9.2.tar.gz
    tar xzf gcc-4.9.2.tar.gz
    cd gcc-4.9.2

    ./contrib/download_prerequisites
    cd ..
    mkdir objdir
    cd objdir
    ../gcc-4.9.2/configure --prefix=/opt/packages/gcc/4.9.2

    make
    sudo make install

Creating modulefiles

    cd /opt/Modules/3.2.10/modulefiles
    sudo mkdir -p compilers/gcc
    sudo mkdir -p libs/gcc/

Module file for the compiler [/opt/Modules/3.2.10/modulefiles/compilers/gcc/4.9.2](https://github.com/arielzn/modules_hpc_server/blob/master/compilers/gcc/4.9.2)

Module file for compiler libs [/opt/Modules/3.2.10/modulefiles/libs/gcc/4.9.2](https://github.com/arielzn/modules_hpc_server/blob/master/libs/gcc/4.9.2)
After creating those files  the command

    module avail

should list

<pre>
--------------------------- /opt/Modules/versions/ --------------------------------
3.2.10

----------------------- /opt/Modules/3.2.10/modulefiles ---------------------------
compilers/gcc/4.9.2 libs/gcc/4.9.2      modules
</pre>

and with

    module load compilers/gcc/4.9.2

the corresponding version of gcc should be loaded.
