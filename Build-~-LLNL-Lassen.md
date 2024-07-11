# Building PETSc and ABLATE using GCC
1. ssh onto Lassen and request node
  ```bash 
  ssh USERNAME@lassen.llnl.gov
  
  # Get on to a compute node
  #https://hpc.llnl.gov/training/tutorials/livermore-computing-psaap3-quick-start-tutorial
  lalloc 1 -q pdebug

  ```

2. Load the required modules
  ```bash
  module load cmake/3.23.1 essl gcc/10.2.1
  export CC=mpicc CXX=mpicxx FC=mpifort
  export CFLAGS='-g -O3 -mtune=native -mcpu=native'
  export FFLAGS='-g -O3 -mtune=native -mcpu=native'
  export CXXFLAGS='-g -O3 -mtune=native -mcpu=native'
  ```
3. Find the correct BLAS and Lapack libraries
  ```bash
  BLAS_LIBRARIES="${ESSLLIBDIR64}/libessl.so;${ESSLLIBDIR64}/liblapackforessl_.so;${ESSLLIBDIR64}/liblapackforessl.so;-lm;-ldl"
  BLAS_LIBRARIES_PETSC="[${ESSLLIBDIR64}/libessl.so,${ESSLLIBDIR64}/liblapackforessl_.so,${ESSLLIBDIR64}/liblapackforessl.so,-lm,-ldl]"
  ```

4.a Clone PETSc
  ```bash
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout 51e57fa91456fab6fbb6935b9d010eeb7ae5234e


  export PETSC_DIR="$PWD"
  export PETSC_ARCH="arch-ablate-opt"
  export CMAKE_BUILD_PARALLEL_LEVEL=40
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  ```

4.b Configure/Build PETSc
  ```bash
./configure --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpif90 \
        CFLAGS=$CFLAGS FFLAGS=$FFLAGS CXXFLAGS=$CXXFLAGS \
	--with-make-np=40 \
	--with-blas-lib=$BLAS_LIBRARIES_PETSC \
	--with-lapack-lib=$BLAS_LIBRARIES_PETSC \
	--download-hdf5 \
        --with-debugging=0 --download-ctetgen --download-tetgen --download-egads \
	--download-metis --download-mumps --download-parmetis --download-scalapack \
	--download-slepc --download-suitesparse --download-superlu_dist --download-triangle \
	--download-opencascade --download-zlib --with-libpng --with-64-bit-indices=1 --download-kokkos \
        --download-kokkos-commit=3.7.01

  #Build PETSc following on screen directions
make -j40  all
  ```  

5. Clone ABLATE
  ```bash
  cd ../
  # if using the latest main branch of ablate
  git clone https://github.com/UBCHREST/ablate.git
  cd ablate
  cd ../

  # Zerork fork
  # git clone https://github.com/kolosret/ablate.git
  
  #  git checkout zerork_cuda
  


  ```

6. Configure and Build
  ```bash
  export ABLATE_GPU=CUDA

  # configure
  mkdir ablateOpt
  cd ablateOpt
  cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_GPU=ON -DBLAS_LIBRARIES:STRING=${BLAS_LIBRARIES} -B . -S ../ablate
  
  # make
  make -j40
  ```

7. Run Tests
  ```bash
  export TEST_MPI_COMMAND=srun
  ctest
  ``` 

