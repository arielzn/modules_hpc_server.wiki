
First install the Intel Parallel Studio XE with the provided install script in a location as e.g. `/opt/intel/composer_xe_2015.1.133/` for version 2015 update 1.

Then, the module files must be created to load the corresponding environment. It is a good idea to create a module for the compilers and another one for the packaged MKL libraries on that version, this allow more freedom at load time. For example, MKL libraries can be loaded alone to be used with GNU compilers.

Module for compilers [/opt/Modules/3.2.10/modulefiles/compilers/intel/2015u1](https://github.com/arielzn/modules_hpc_server/blob/master/compilers/intel/2015u1)

Module for MKL [/opt/Modules/3.2.10/modulefiles/compilers/intel/2015u1](https://github.com/arielzn/modules_hpc_server/blob/master/libs/mkl/11.2.1)

Module to handle the license [/opt/Modules/3.2.10/modulefiles/licenses/intel](https://github.com/arielzn/modules_hpc_server/blob/master/licenses/intel)
You must put the .lic license file you got in one of the directories specified in the license module.
