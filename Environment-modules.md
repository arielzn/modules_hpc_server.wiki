
### Building environment-modules package

Required dependencies to build from source

    sudo apt-get install tcl tcl8.4-dev

get the source package

    wget http://downloads.sourceforge.net/project/modules/Modules/modules-3.2.10/modules-3.2.10.tar.gz

    tar xzf modules-3.2.10.tar.gz

    cd modules-3.2.10

Create custom install directory 

    sudo mkdir /opt/Modules

    sudo mkdir /opt/Modules/versions

Configure install directory and make install

    ./configure  --prefix=/opt/ --with-module-path=/opt/Modules/3.2.10/modulefiles/ --with-version-path=/opt/Modules/versions/

    sudo make

    sudo make install

Setup modules init for bash shell

Create this file to load environment at login `/etc/profile.d/modules.sh`

<pre><code class="bash">
#----------------------------------------------------------------------#
# system-wide profile.modules                                          #
# Initialize modules for all sh-derivative shells                      #
#----------------------------------------------------------------------#
trap "" 1 2 3

case "$0" in
    -bash|bash|*/bash) . /opt/Modules/3.2.10/init/bash ;;
       -ksh|ksh|*/ksh) . /opt/Modules/3.2.10/init/ksh ;;
       -zsh|zsh|*/zsh) . /opt/Modules/3.2.10/init/zsh ;;
          -sh|sh|*/sh) . /opt/Modules/3.2.10/init/sh ;;
                    *) . /opt/Modules/3.2.10/init/sh ;;  # default for scripts
esac

trap - 1 2 3
</code></pre>


Comment in `/opt/Modules/3.2.10/init/.modulespath` the line
<pre>/opt/Modules/3.2.10/modulefiles/				# General module files</pre>


Finally, login into another remote shell and verify that

    module avail

works.

