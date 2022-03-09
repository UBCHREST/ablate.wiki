1. SSH onto Quartz

  ```bash 
  ssh -l USERNAME quartz.llnl.gov
    
  ```

1. Load the required modules

  ```bash

  # gcc
  module load mkl/2019.0
  module load valgrind/3.16.1
  module load gcc/10.2.1
  module load  cmake/3.21.1 
  
  ```

1. Clone PETSc

  ```bash
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  ```

1. Configure/Build PETSc
 
  ```bash
  ./configure PETSC_ARCH=arch-ablate-opt-gcc  --download-ctetgen --download-egads --download-hdf5 --download-metis --download-mumps --download-netcdf --download-p4est --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-tchem --download-triangle --download-zlib --download-opencascade --with-blaslapack-dir=$MKLROOT  --with-debugging=0 --with-libpng --with-64-bit-indices=1 --with-valgrind-dir=$VAL_DIR --with-cc=mpicc --with-cxx=mpicxx  --with-fc=mpif90 

   # Build PETSc
   
  ```

1. Export the env variables (include in any sbatch script)
	
  ```bash
  export PETSC_DIR="/PATH/TO/PETSC/DIR"
  export PETSC_ARCH="arch-ablate-opt-gcc" # arch-ablate-debug or arch-ablate-opt
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  
  # Include the bin directory to access mpi commands
  export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"
  ```
 
1.  Clone ABALTE
  
  ```bash
  git clone https://github.com/USERNAME/ablate.git
  ```


1. Configure and Build
  ```bash
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate  
  ```

1. Run Tests
  ```bash
  export TEST_MPI_COMMAND=srun
  ctest
  ```