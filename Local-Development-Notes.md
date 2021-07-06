### 2021/07/05 PETSc Branch
There is currently an incompatibility between the main PETSc branch and ABLATE.  For now you must checkout the the release branch of PETSc before configuring/building.

```bash
git checkout release
```

### 2021/07/05 Apple M1 Macs
PETSc cannot seem to find libpng.  You must specify its location.  If installed with HomeBrew follow this example.

```bash
./configure --with-fc=gfortran  --download-mpich --download-fblaslapack  --download-mpich --download-fblaslapack --download-ctetgen   --download-egads --download-fftw --download-hdf5 --download-metis          --download-ml --download-mumps --download-netcdf --download-p4est           --download-parmetis --download-pnetcdf --download-scalapack           --download-slepc --download-suitesparse --download-superlu_dist           --download-triangle --with-slepc --download-zlib --with-libpng-dir=/opt/homebrew/Cellar/libpng/1.6.37 --download-tchem 
```
