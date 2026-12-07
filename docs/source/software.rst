Software
===========

Using existing software
-------------------------

Fleck contains various scientific codes and libraries that may be useful to you. Here is the current list, which can be accessed using ``module avail``.

.. code-block:: console

  (base) [vishnura@fleck ~]$ module avail

  -------------------------------------------------------------------------- /cm/local/modulefiles --------------------------------------------------------------------------
   boost/1.81.0               cm-nvfwupd/2.1.1    cuda-dcgm/4.5.2        gmp/6.3.0       (L)    luajit          mpc/1.3.1  (L)    prs               shared            (L)
   cluster-tools-dell/11.0    cm-pmix3/3.1.7      dot                    hwloc2/2.8.0           mariadb-libs    mpfr/4.2.1 (L)    python3           slurm/slurm/25.05 (L)
   cluster-tools/11.0         cm-pmix4/4.1.3      freeipmi/1.6.16        ipmitool/1.8.19        module-git      null              python312         ucx/1.18.0
   cm-bios-tools              cmd                 gcc/14.2.0      (L)    lua/5.4.7              module-info     openldap          sedutil/1.16.0

  ------------------------------------------------------------------------- /usr/share/modulefiles --------------------------------------------------------------------------
   DefaultModules (L)

  ------------------------------------------------------------------------- /cm/shared/modulefiles --------------------------------------------------------------------------
   blas/gcc/64/3.11.0                 hdf5/1.14.0                  mvapich2/gcc/64/2.3.7                               oneAPI/2026.1.0.192/mkl/2026.1
   bonnie++/2.00a                     hdf5_18/1.8.21               netcdf/gcc/64/gcc/64/4.9.2                          oneAPI/2026.1.0.192/mpi/2021.18
   cm-pmix3/3.1.7                     hwloc/1.11.13                netperf/2.7.0                                       oneAPI/2026.1.0.192/tbb/2023.1
   cm-pmix4/4.1.3                     hwloc2/2.8.0                 oneAPI/2026.1.0.192/ccl/2022.1.0                    oneAPI/2026.1.0.192/tcm/1.5
   cmake/4.4.2                        iozone/3.494                 oneAPI/2026.1.0.192/compiler-intel-llvm/2026.1.0    oneAPI/2026.1.0.192/umf/1.1.0
   cuda12.9/blas/12.9.1               iperf/3.17.1                 oneAPI/2026.1.0.192/compiler-rt/2026.1.0            openblas/dynamic/0.3.28
   cuda12.9/fft/12.9.1                lammps/gcc-2026.08           oneAPI/2026.1.0.192/compiler/2026.1.0               openmpi/gcc/64/4.1.8
   cuda12.9/toolkit/12.9.1            lammps/intel-2026.08  (D)    oneAPI/2026.1.0.192/debugger/2026.1.0               orca/6.1.1-418
   default-environment                lapack/gcc/64/3.11.0         oneAPI/2026.1.0.192/dev-utilities/2025.3.0          ucx/1.18.0
   fftw3/openmpi/gcc/64/3.3.10        miniconda/3-26.5.3-2         oneAPI/2026.1.0.192/dpl/2022.13
   globalarrays/openmpi/gcc/64/5.8    mpich/ge/gcc/64/4.1.1        oneAPI/2026.1.0.192/intel_ipp_intel64/2026.0


If you desire to access any of these, use the ``module load`` command, for example

.. code-block:: console

  (base) [vishnura@fleck ~]$ module load orca
  (base) [vishnura@fleck ~]$ 

To remove a module from your environment, use the ``module unload`` command
