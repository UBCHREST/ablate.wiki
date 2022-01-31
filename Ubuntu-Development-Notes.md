### Installing the latest CMake manually on Ubuntu 20.04 LTS

Ubuntu 20.04 LTS has CMake 3.16.3 and PETSc requires CMake 3.18 or newer. The latest CMake can be installed globally as follows.

[Download the latest CMake binary](https://cmake.org/download/).

Then, create a dummy package so that the dependencies in apt are satisfied. (In other words, so that apt thinks you have CMake installed.) You can create a template equivs file with `equivs-control cmake.ctl` (per [this tutorial](https://shallowsky.com/blog/linux/install/blocking-deb-dependencies.html)). Then modify the file to state the following:

```
Section: misc
Priority: optional
Standards-Version: 3.9.2

Package: cmake
Version: 3.22.2
Provides: cmake
Description: cmake dummy package
 This package provides dpkg with the information that cmake is installed.
```

Then this can be built into a deb file and installed:

```
equivs-build cmake.ctl
sudo dpkg -i cmake-dummy_3.22.2_all.deb
```

Extract the CMake archive to `/usr/local/stow/`. Then CMake can be installed (modifying the CMake version number in the directory name as appropriate) via:

```
sudo mv -v cmake-3.22.2-linux-x86_64/ /usr/local/stow/
cd /usr/local/stow/
sudo stow cmake-3.22.2-linux-x86_64/
```

If you want to uninstall this version of CMake you can run the following:

```
cd /usr/local/stow/
sudo stow -D cmake-3.22.2-linux-x86_64/
```

The `cmake-3.22.2-linux-x86_64/` directory will remain in `/usr/local/stow/` but the symlinks to `/usr/local/bin/` and other places will be removed.

You may run into a difficulty like this: For me (Ben Trettel), `/usr/local/man/` was a symlink to basically an empty series of directories in `/usr/local/share/man/`, so I deleted the symlink and recreated those directories at `/usr/local/man/`.

### Compiling PETSc with Ubuntu packages for BLAS and LAPACK

```
sudo apt install libblas-dev liblapack-dev
./configure PETSC_ARCH=arch-ablate-debug --download-mpich --download-ctetgen \
   --download-egads --download-fftw --download-hdf5 --download-metis \
   --download-ml --download-mumps --download-netcdf --download-p4est \
   --download-parmetis --download-pnetcdf --download-scalapack \
   --download-slepc --download-suitesparse --download-superlu_dist \
   --download-triangle --with-slepc --download-zlib --with-libpng \
   --download-tchem --download-opencascade \
   --with-blas-lib=/usr/lib/x86_64-linux-gnu/blas/libblas.a \
   --with-lapack-lib=/usr/lib/x86_64-linux-gnu/lapack/liblapack.a
```