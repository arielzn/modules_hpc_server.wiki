# Slurm build from source

## Install dependencies and build source

Prerequsites

    sudo apt-get install munge libmunge2 libglib2.0-dev libmunge-dev  liblua5.2-dev libpam0g-dev libssl-dev perl-modules

In case we'll want [accounting](https://computing.llnl.gov/linux/slurm/accounting.html) afterwards 

    sudo apt-get install mysql-server libmysqlclient-dev

### Install of version 14.11.3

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

Diff between default files and the ones modified for a standalone server being Frontend and Node

<pre>
--- /usr/local/etc/slurm/slurm.conf.example	
+++ /usr/local/etc/slurm/slurm.conf	
@@ -9,7 +9,7 @@
 # See the slurm.conf man page for more information.
 #
-ClusterName=linux
-ControlMachine=linux0
-#ControlAddr=
+#ClusterName=linux
+ControlMachine=srvulx13
+ControlAddr=127.0.0.1
 #BackupController=
 #BackupAddr=
@@ -22,6 +22,6 @@
 #JobCredentialPrivateKey=
 #JobCredentialPublicCertificate=
-StateSaveLocation=/tmp
-SlurmdSpoolDir=/tmp/slurmd
+StateSaveLocation=/tmp/slurm
+SlurmdSpoolDir=/var/spool/slurm
 SwitchType=switch/none
 MpiDefault=none
@@ -32,5 +32,5 @@
 CacheGroups=0
 #FirstJobId=
-ReturnToService=0
+ReturnToService=1
 #MaxJobCount=
 #PlugStackConfig=
@@ -44,5 +44,6 @@
 #TaskProlog=
 #TaskEpilog=
-#TaskPlugin=
+TaskPlugin=task/cgroup
+#TaskPluginParam=Cores
 #TrackWCKey=no
 #TreeWidth=50
@@ -63,6 +64,7 @@
 #SchedulerPort=
 #SchedulerRootFilter=
-SelectType=select/linear
 FastSchedule=1
+SelectType=select/cons_res
+SelectTypeParameters=CR_Core,CR_ONE_TASK_PER_CORE
 #PriorityType=priority/multifactor
 #PriorityDecayHalfLife=14-0
@@ -75,8 +77,8 @@
 #
 # LOGGING
-SlurmctldDebug=3
-#SlurmctldLogFile=
-SlurmdDebug=3
-#SlurmdLogFile=
+SlurmctldDebug=verbose
+SlurmctldLogFile=/var/log/slurm/slurmctld.log
+SlurmdDebug=verbose
+SlurmdLogFile=/var/log/slurm/slurmd.log
 JobCompType=jobcomp/none
 #JobCompLoc=
@@ -93,4 +95,5 @@
 #
 # COMPUTE NODES
-NodeName=linux[1-32] Procs=1 State=UNKNOWN
-PartitionName=debug Nodes=linux[1-32] Default=YES MaxTime=INFINITE State=UP
+GresTypes=gpu
+NodeName=localhost RealMemory=48000 Sockets=2 CoresPerSocket=12 ThreadsPerCore=1 Gres=gpu:2 State=UNKNOWN
+PartitionName=monako Nodes=localhost Default=YES MaxTime=INFINITE State=UP
</pre>

<pre>
--- /usr/local/etc/slurm/slurmdbd.conf.example	
+++ /usr/local/etc/slurm/slurmdbd.conf	
@@ -13,7 +13,7 @@
 #
 # Authentication info
 AuthType=auth/munge
-#AuthInfo=/var/run/munge/munge.socket.2
+AuthInfo=/var/run/munge/munge.socket.2
 #
 # slurmDBD info
 DbdAddr=localhost
@@ -35,5 +35,5 @@
 #StoragePort=1234
 StoragePass=password
 StorageUser=slurm
-#StorageLoc=slurm_acct_db
+StorageLoc=slurm_acct_db
</pre>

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

In order to create the `/dev/nvidia0` and `/dev/nvidia1` devices, a cuda code must be run as root. 

Like for example the deviceQuery provided in `/opt/cuda/6.5/samples/1_Utilities/deviceQuery`

After compiling run as

    sudo ./deviceQuery

* Hyperthreading

It is common wisdom for intensive parallel codes (specially MPI) to disable hyperthreaded cores.

If we can not control/disable them from the BIOS, we can do

      sudo for i in $(seq 24 47); do echo 0 >/sys/devices/system/cpu/cpu$i/online; done

* Finally, start both slurm daemons

      sudo /etc/init.d/slurmctld start
      sudo /etc/init.d/slurmd start
