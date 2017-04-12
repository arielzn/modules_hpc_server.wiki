
## Build environment-modules package

Required dependencies to build from source

    sudo apt-get install tcl tcl8.4-dev

Create custom install directory 

    sudo mkdir /opt/Modules
    sudo mkdir /opt/Modules/versions

Get the source package

    wget http://downloads.sourceforge.net/project/modules/Modules/modules-3.2.10/modules-3.2.10.tar.gz
    tar xzf modules-3.2.10.tar.gz
    cd modules-3.2.10

Configure install directory, build and install:

    ./configure  --prefix=/opt/ --with-module-path=/opt/Modules/3.2.10/modulefiles/ --with-version-path=/opt/Modules/versions/
    make
    sudo make install

Create this file to define the required environment variables at login [/etc/profile.d/modules.sh](https://github.com/arielzn/modules_hpc_server/blob/master/config_files/modules.sh)

Comment in `/opt/Modules/3.2.10/init/.modulespath` the line
<pre>/opt/Modules/3.2.10/modulefiles/		# General module files</pre>

Logout, login and verify that

    module avail

works.

