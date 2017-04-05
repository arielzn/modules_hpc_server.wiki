# Nvidia drivers and Cuda SDK

## Custom ppa to get latest nvidia drivers

    sudo apt-get remove nvidia-*

Added to `/etc/apt/sources.list`

<pre>
##### to get latest nvidia drivers
deb http://ppa.launchpad.net/xorg-edgers/ppa/ubuntu trusty main 
deb-src http://ppa.launchpad.net/xorg-edgers/ppa/ubuntu trusty main
</pre>

Get the repository keys and upgrade package list.

<pre>
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8844C542

sudo apt-get update

sudo apt-get upgrade
</pre>

According to nvidia website latest drivers to date (Jan-2015) for the  Nvidia Quadro K4000 board is v340.65 

    sudo apt-get install nvidia-340 libcuda1-340  nvidia-opencl-icd-340 nvidia-340-uvm --no-install-recommends

After reboot it can be checked with

   cat /proc/driver/nvidia/version

which version is being used.


To avoid kernel upgrades later

    sudo apt-mark hold linux-generic linux-headers-generic linux-image-generic

    sudo apt-mark hold linux-headers-3.13.0-44 linux-headers-3.13.0-44-generic linux-image-3.13.0-44-generic linux-image-extra-3.13.0-44-generic


## Installing CUDA SDK

Prerequesites

    sudo apt-get install libx11-dev libxmu-dev libxi-dev  libglu1-mesa-dev

    wget  http://developer.download.nvidia.com/compute/cuda/6_5/rel/installers/cuda_6.5.14_linux_64.run

    chmod +x cuda_6.5.14_linux_64.run

    ./cuda_6.5.14_linux_64.run

Install steps:

* avoid driver installation
* yes to cuda Toolkit
* set /opt/cuda/6.5  installdir
* no to symlink
* yes to samples
* /opt/cuda/6.5/samples   samples location

Module file to load cuda SDK environment `/opt/Modules/3.2.10/modulefiles/cuda/6.5`

<pre>
#%Module1.0#####################################################################
##
## cuda modulefile
##
## modulefiles/modules.  Generated from modules.in by configure.
##
proc ModulesHelp { } {
        global version prefix

        puts stderr "\tCUDA 6.5"
}

module-whatis   "NVIDIA CUDA Toolkit 6.5 (nvcc, CUDA support, OpenCL support)"

# for Tcl script use only
set     version         6.5
set     prefix          /opt/cuda/6.5

# Pinned memory that works with RDMA
setenv CUDA_NIC_INTEROP 1

prepend-path    PATH            ${prefix}/bin
prepend-path    CPATH           ${prefix}/include
prepend-path    MANPATH         ${prefix}/doc/man
prepend-path    LIBRARY_PATH    ${prefix}/lib
prepend-path    LIBRARY_PATH    ${prefix}/lib64
prepend-path    LD_LIBRARY_PATH ${prefix}/lib
prepend-path    LD_LIBRARY_PATH ${prefix}/lib64
</pre>


## Upgrading driver version

 To date (25/03/2015) latest drivers are 346.47. They are released in ppa xorg-edgers as nvidia-346

    sudo apt-get update

    sudo apt-get remove nvidia-* libcuda1-340

    sudo apt-get install nvidia-346 nvidia-346-uvm nvidia-libopencl1-346 nvidia-opencl-icd-346 libcuda1-346  --no-install-recommends

