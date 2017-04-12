# Slurm build from source

## Install dependencies and build source

Prerequsites

    sudo apt-get install munge libmunge2 libglib2.0-dev libmunge-dev  liblua5.2-dev libpam0g-dev libssl-dev perl-modules

In case we'll want [accounting](https://computing.llnl.gov/linux/slurm/accounting.html) afterwards 

    sudo apt-get install mysql-server libmysqlclient-dev

### Install version 14.11.3

We'll keep config files in a common dir (in case we upgrade Slurm later)

    sudo mkdir /usr/local/etc/slurm

Custom install dir and installation:

    sudo mkdir /opt/slurm/14.11.3

    wget http://www.schedmd.com/download/latest/slurm-14.11.3.tar.bz2

    tar xf slurm-14.11.3.tar.bz2

    cd slurm-14.11.3

    ./configure --prefix=/opt/slurm/14.11.3  --sysconfdir=/usr/local/etc/slurm

    make -j 8

    sudo make install


Copying default config files to sysconfdir

    sudo cp etc/*conf* /usr/local/etc/slurm/

    sudo cp etc/slurm.epilog.clean /usr/local/etc/slurm/

The config files are setup as can be seen in the diffs for [/usr/local/etc/slurm/slurm.conf](https://github.com/arielzn/modules_hpc_server/blob/master/slurm/slurm.conf.diff) and [/usr/local/etc/slurm/slurmdbd.conf](https://github.com/arielzn/modules_hpc_server/blob/master/slurm/slurmdbd.conf.diff) .

Notice that at the end of the slurm.conf file must be defined the specific characteristics of your server. 
In this example is a dual socket motherboard with 12-cores each (Xeon E5-2695), 48GB of RAM, 2 GPUs and we don't want to use hyperthreading.
The same machine will be running the slurm daemons and performing the computations, so the only Node in the main queue is the localhost itself.

Creating _slurm_ system user required to run the daemons

    sudo adduser --system --uid 2000 --no-create-home --group slurm

Creating slurm log and spool directories

    sudo mkdir /var/spool/slurm
    sudo mkdir /var/log/slurm
    sudo chown slurm:slurm /var/spool/slurm
    sudo chown slurm:slurm /var/log/slurm

Creating init files for daemons (attached at the bottom)

Controller daemon to be started on the server 
[/etc/init.d/slurmctld](https://github.com/arielzn/modules_hpc_server/blob/master/slurm/slurmctld)

Client daemon to be started on every node 
[/etc/init.d/slurmd](https://github.com/arielzn/modules_hpc_server/blob/master/slurm/slurmd)

Database daemon to be started on the server and every node 
[/etc/init.d/slurmdbd](https://github.com/arielzn/modules_hpc_server/blob/master/slurm/slurmdbd)


Creating file `/etc/profile.d/slurm.sh` to modify environment variables for custom SLURM location.
We also define there some nice format to print queue and machine(s) information.

<pre>
export MANPATH=$MANPATH:/opt/slurm/14.11.3/share/man
export LIBRARY_PATH=$LIBRARY_PATH:/opt/slurm/14.11.3/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/slurm/14.11.3/lib
export CPATH=$CPATH:/opt/slurm/14.11.3/include/slurm
export PATH=$PATH:/opt/slurm/14.11.3/bin

## Slurm env variables
export SQUEUE_FORMAT="%8i %15u  %.9P %.14j %.8T %.12M  %.4D  %.3C %.8b  %.20e"
export SINFO_FORMAT="%10P %.5a %.12l %.8D %.6t %.10N %.7G %.15C"
</pre>

Logout and login to make these changes effective

## Startup SLURM for the first time

Initializing munge

    sudo sh -c 'dd if=/dev/urandom bs=1 count=1024 >/etc/munge/munge.key'
    chown munge:munge /etc/munge/munge.key
    chmod 400 /etc/munge/munge.key

Line added in `/etc/default/munge`

<pre>OPTIONS="--force"</pre>

Start daemons

    sudo /etc/init.d/munge start
    sudo /etc/init.d/slurmctld start
    sudo /etc/init.d/slurmd start

If everything starts successfully, `squeue` should return

<pre>JOBID PARTITION           NAME     USER    STATE      TIME  NODE  CPU              END_TIME</pre>

If not try executing

    sudo /opt/slurm/14.11.3/bin/scontrol update NodeName=localhost State=RESUME


## Start Slurm after reboot

* GPU devices

For some reason the device files for the GPUs are not created at boot time.
In order to make the system aware of the `/dev/nvidia0` and `/dev/nvidia1` devices, a cuda code must be run as root. 

Like for instance the deviceQuery sample provided in `/opt/cuda/6.5/samples/1_Utilities/deviceQuery`

After compiling it run as

    sudo ./deviceQuery

* Hyperthreading

It is common wisdom for intensive parallel codes (specially MPI) to disable hyperthreaded cores.

If we can not control/disable them from the BIOS, we can do

      sudo for i in $(seq 24 47); do echo 0 >/sys/devices/system/cpu/cpu$i/online; done

* Finally, start both slurm daemons

      sudo /etc/init.d/slurmctld start
      sudo /etc/init.d/slurmd start
