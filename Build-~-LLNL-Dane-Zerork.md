# This is a parallel build for PETSC and ABLATE on Dane (TOSS4) with gcc.
1. ssh onto Dane and request node and create a build_dane.sh file
  ```bash 
  ssh -l USERNAME dane.llnl.gov

  nano build_dane.sh

  ```
2. copy the following content into the file
  ```bash
  #!/bin/bash
  #SBATCH -N 1
#SBATCH -J ablateBuild
#SBATCH -t 02:00:00
#SBATCH -p pbatch
#SBATCH -A sunyb

module load gcc/10.3.1-magic
module load cmake mkl hdf5-parallel
module load openmpi
export CC=mpicc CXX=mpicxx FC=mpif90
export CMAKE_BUILD_PARALLEL_LEVEL=112

# clone petsc
git clone https://gitlab.com/petsc/petsc.git
cd petsc
git checkout main

export PETSC_DIR="$PWD"
export PETSC_ARCH="arch-ablate-opt"

# configure pets in parallel
./configure --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpif90 \
	--with-make-np=112 \
	--with-blaslapack-dir=/usr/tce/packages/mkl/mkl-2022.1.0/lib/intel64/ \
	--download-hdf5 \
        --with-debugging=0 --download-ctetgen --download-tetgen --download-egads \
	--download-metis --download-mumps --download-parmetis --download-scalapack \
	--download-slepc --download-suitesparse --download-superlu_dist --download-triangle \
	--download-opencascade --download-zlib --with-libpng --with-64-bit-indices=1 --download-kokkos \
        --download-kokkos-commit=3.7.01

# make petsc
make -j112  all

cd ../

# clone ablate

#latest ablate:
# git clone https://github.com/UBCHREST/ablate.git

#ablate with zerork:
git clone https://github.com/kolosret/ablate.git
cd ablate
git checkout zerork
cd ../

export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"

# configure and build ablate
mkdir ablateOpt
cd ablateOpt
cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate
make -j112

# For running the tests
#export TEST_MPI_COMMAND=srun
#ctest -j4


  ```

Building zerork separately either in debug mode or from your own fork

  ```bash
git clone https://github.com/llnl/zero-rk.git
cd zero-rk
mkdir build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=../../zerork -DCMAKE_BUILD_TYPE=Release  #or with -DCMAKE_BUILD_TYPE=Debug
make -j112 install
cd ../../zerork
export ZERORK_DIR=${PWD}
cd ../

  ```

If you are using this build make sure to load in the right mkl in your running script. 
