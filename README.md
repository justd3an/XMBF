# XMBF

Description: http://www.stefanmeinel.com/software/XMBF/

## Build instructions for Linux:

*Required software:*

* GNU Scientific Library
* libxml++
* Boost C++ Libraries

*Compiling:*

A Makefile is provided. Adjust if necessary, then run "make".

## Building on macOS (this fork, no admin rights needed)

This fork ports XMBF from libxml++ 2.6 to **libxml++ 5.0**, so it builds on macOS
(including Apple Silicon) against libraries from a conda-forge environment, with
no Homebrew, MacPorts or `sudo`. The fitting code itself is unchanged.

*1. Create the environment* (needs [Miniforge](https://github.com/conda-forge/miniforge), which installs in your home folder):

    mamba create -n xmbf -c conda-forge gsl libxmlpp libxml2-devel boost-cpp pkg-config openmpi cxx-compiler make

*2. Build:*

    make -f Makefile_mac          # serial XMBF
    make -f Makefile_mac_mpi      # XMBF_mpi (parallel bootstrap -b / multifit -m)

Both Makefiles look for the environment at `~/miniforge3/envs/xmbf`. If yours is
elsewhere, pass its path: `make -f Makefile_mac XMBF_ENV=/path/to/env`. The
executables remember where the libraries are, so they run without activating the
environment.

*3. Run:* `./XMBF -o output.xml input.xml`, or `mpirun -np 4 ./XMBF_mpi ...` using
the `mpirun` from the environment.

*Notes:*

* Because the source now uses the libxml++ 5.0 API, the original Linux `Makefile`
  needs libxml++ 5.0 too (`pkg-config --cflags --libs libxml++-5.0`), not 2.6.
* The quad-precision build (`Makefile_mpack_qd`) has not been ported to macOS.
* Checked against an existing analysis: rerunning 13,503 saved fits reproduced the
  stored parameters to within 4e-4 of each fit's statistical error, and the
  jackknife averages to 6 decimal places.
