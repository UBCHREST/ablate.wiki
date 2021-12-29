### 2021/10/27 Configuration Script for M1
The following scripts work on Apple M1 processors for macOS Monterery

```bash
./configure PETSC_ARCH=arch-ablate-debug --with-debugging=1 --download-mpich --download-ctetgen       --download-egads --download-fftw --download-hdf5 --download-metis --download-ml --download-mumps --download-netcdf --download-p4est       --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist       --download-triangle --with-slepc --download-zlib  --download-libpng  --download-tchem=https://github.com/UBCHREST/tchemv1.git --download-tchem-commit=5877d14 --download-opencascade

./configure PETSC_ARCH=arch-ablate-opt  --with-debugging=0  --download-mpich --download-ctetgen       --download-egads --download-fftw --download-hdf5 --download-metis --download-ml --download-mumps --download-netcdf --download-p4est       --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist       --download-triangle --with-slepc --download-zlib  --download-libpng  --download-tchem=https://github.com/UBCHREST/tchemv1.git --download-tchem-commit=5877d14  --download-opencascade
```

### ~~2021/07/05 PETSc Branch~~
ABLATE is now built against the latest main branch of PETSc.
~~There is currently an incompatibility between the main PETSc branch and ABLATE.  For now you must checkout the the release branch of PETSc before configuring/building.~~

```bash
git checkout release
```

### 2021/07/05 Apple M1 Macs
PETSc cannot seem to find libpng.  You must specify its location.  If installed with HomeBrew follow this example.

```bash
./configure --with-fc=gfortran  --download-mpich --download-fblaslapack  --download-mpich --download-fblaslapack --download-ctetgen   --download-egads --download-fftw --download-hdf5 --download-metis          --download-ml --download-mumps --download-netcdf --download-p4est           --download-parmetis --download-pnetcdf --download-scalapack           --download-slepc --download-suitesparse --download-superlu_dist           --download-triangle --with-slepc --download-zlib --with-libpng-dir=/opt/homebrew/Cellar/libpng/1.6.37 --download-tchem 
```

The latest toolkit cannot find libgcc_s.1.1.dylib.  A temporary fix for this is to specify the library path directly in ablate/CMakeLists.txt by adding one of the following to the end.

```Cmake
target_link_directories(ablateCore PUBLIC /opt/homebrew/Cellar/gcc/11.2.0_3/lib/gcc/11)
```
or depending upon gcc version
```Cmake
target_link_directories(ablateCore PUBLIC /opt/homebrew/Cellar/gcc/11.2.0/lib/gcc/11/)
```