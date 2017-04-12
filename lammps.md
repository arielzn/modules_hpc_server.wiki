## Build with Intel and MKL

Retrieve source and uncompress

    tar xf lammps-stable.tar.gz
    cd lammps-XXX/

Load compiler and MKL

    module load mpi/openmpi/1.8.4_intel2015u1 libs/mkl/11.2.1

### Pre-build packages

If we want the following extra packages:

* lib/meam and lib/reax

        cd lib/package
         make -f Makefile.ifort

  edit `Makefile.lammps` to get

<pre>
  # Settings that the LAMMPS build will import when this package library is used

  meam_SYSINC =
  meam_SYSLIB = -lifport -lifcore -limf -lsvml
  meam_SYSPATH =
</pre>

* lib/poems

        cd lib/poems
        make -f Makefile.icc
        cp Makefile.lammps.empty Makefile.lammps

### Main source

Standing in `lammps-XXX/src/`, create the Makefile for Intel, Openmpi and MKL.

    cp MAKE/OPTIONS/Makefile.icc_openmpi MAKE/MINE/Makefile.icc_openmpi_mkl

Edit corresponding lines in `MAKE/MINE/Makefile.icc_openmpi_mkl` to get

    FFT_INC =       -DFFT_MKL -DFFT_SINGLE
    FFT_LIB =       -lmkl_intel_lp64 -lmkl_sequential -lmkl_core

Choose all your desired packages and compile

    make yes-xxxx
    make -j 4 icc_openmpi_mkl

