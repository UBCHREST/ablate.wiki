### 2021/07/06 TChem on CCR
After building PETSc (with TChem) and trying to build ABLATE you may receive an error linking TChem as a result of missing the -fPIC flag.  It looks like compile flags are not being passed to the TChem configure.  A temporary workaround is to export the flags before configuring PETSc.

```bash
export CFLAGS="-fPIC -fstack-protector -g3"
./configure       --with-mpi-dir=${I_MPI_ROOT}/intel64/      --with-hdf5-dir=${HDF5} --download-ctetgen --download-fftw   	    --download-egads --download-metis  	    --download-ml --download-mumps --download-netcdf --download-p4est  	    --download-parmetis --download-pnetcdf --download-scalapack  	    --download-slepc --download-suitesparse --download-superlu_dist  	    --download-triangle --with-zlib --with-libpng --download-tchem
```
