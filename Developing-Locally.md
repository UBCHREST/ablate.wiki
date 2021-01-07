## Install System Specific Prerequisites
### macOS
1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835) using the Mac AppStore
2. Using the terminal, install the command line tools and accept the license
 
 ```bash
 sudo xcode-select --install 
 sudo xcodebuild -license
 ```
3. It is recommended to use a package manager to install other prerequisites.  The following directions will assume [Homebrew](https://brew.sh) has been installed, but alternative methods could be used.
4. Install prerequisites ```brew install cmake autoconf automake libtool libpng gfortran pkg-config clang-format```

### Ubuntu
1. Using the terminal, install the required prerequisites
 
 ```bash
 sudo apt-get update
 sudo apt-get install build-essential gfortran git cmake autoconf automake git python3-distutils libpng-dev libtool clang-format
 ```

## Install PETSc
The framework requires that PETSc be configured and build with certain options.  Detailed instructions for installing PETSc are available at [https://www.mcs.anl.gov/petsc/documentation/installation.html](https://www.mcs.anl.gov/petsc/documentation/installation.html), but an abbreviated guide is provided for convenience.

1. Clone the PETSc ```git clone -b release https://gitlab.com/petsc/petsc.git petsc```
	- To clone a specific version or commit ```git checkout v3.14.2``` 
2. Configure PETSc with at least the following options from the petsc directory
 
 ```bash
 ./configure  --download-mpich --download-fblaslapack \
 	--download-mpich --download-fblaslapack --download-ctetgen \
 	--download-egads --download-fftw --download-hdf5 --download-metis \
 	--download-ml --download-mumps --download-netcdf --download-p4est \
 	--download-parmetis --download-pnetcdf --download-scalapack \
 	--download-slepc --download-suitesparse --download-superlu_dist \
 	--download-triangle --with-slepc --download-zlib --with-libpng

 ```
3. Determine the PETSC_DIR and PETSC_ARCH values from the output of the configure command.  Look for output similar to:

 ```bash
 ...	
 xxx=========================================================================xxx
  Configure stage complete. Now build PETSc libraries with:
    make PETSC_DIR=/Users/path/petsc PETSC_ARCH=arch-darwin-c-debug all
 xxx=========================================================================xxx
 ```

 Add the following environment variables where PETSC_DIR and PETSC_ARCH are replaced with specified values from the configure command.
 
 ```bash
 export PETSC_DIR="/path/to/petsc-install"
 export PETSC_ARCH="petsc arch name"
 export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
 
 # Include the bin directory to access mpi commands
 export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"
 ```
4. Use the configured build system to compile PETSc ```make all check```	

## Configuring CLion
CLion is a C/C++ IDE that uses cmake files for configuration. These directions outline the steps to running the framework with CLion.

1. Download and Install [CLion](https://www.jetbrains.com/clion/)
2. Open CLion and select *Get From VCS* from the welcome window.
3. Select Git from the *Version Control* drop down and enter the repository url.  It is recommend that you clone your forked version of the repository as outlined in this [guide](https://gist.github.com/Chaser324/ce0505fbed06b947d962).
4. Build and run all tests using the *All CTest* configuration.
  ![Clion All CTest configuration location](figures/clion_ctest_configuration.png)
5. To run the format check in CLion, select the *format-check* build configuration and *build* (hammer icon).
