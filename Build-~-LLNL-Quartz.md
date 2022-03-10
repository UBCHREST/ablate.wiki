# Building PETSc and ABLATE using GCC
1. ssh onto Quartz and request node
  ```bash 
  ssh -l USERNAME quartz.llnl.gov
  
  # Get on to a compute node
  #https://hpc.llnl.gov/training/tutorials/livermore-computing-psaap3-quick-start-tutorial
  salloc -N 1 --time=60:00 -p pdebug

  ```

2. Load the required modules
  ```bash
  module load mkl/2019.0
  module load valgrind/3.16.1
  module load gcc/10.2.1
  module load cmake/3.21.1
  ```

3. Clone PETSc
  ```bash
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  ```

4. Configure/Build PETSc
  ```bash
  ./configure PETSC_ARCH=arch-ablate-opt-gcc  --download-ctetgen --download-egads --download-hdf5 --download-metis --download-mumps --download-netcdf --download-p4est --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-tchem --download-triangle --download-zlib --download-opencascade --with-blaslapack-dir=$MKLROOT  --with-debugging=0 --with-libpng --with-64-bit-indices=1 --with-valgrind-dir=$VAL_DIR --with-cc=mpicc --with-cxx=mpicxx  --with-fc=mpif90 

  #Build PETSc following on screen directions
  ```  

5. Clone ABLATE
  ```bash
  cd ~/
  # if using the latest main branch of ablate
  git clone https://github.com/UBCHREST/ablate.git

  # or your fork
  git clone https://github.com/USERNAME/ablate.git
  ```

6. Configure and Build
  ```bash
  # make the build directory
  mkdir ablateOpt

  # configure
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate

  # make
  make -j 8
  ```

7. Run Tests
  ```bash
  export TEST_MPI_COMMAND=srun
  ctest
  ``` 

 