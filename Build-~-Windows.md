# WSL & Ablate Step-By-Step

1. Install WSL Ubuntu following the directions provided by [Microsoft](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

2. Once installed open the Ubuntu terminal and install perquisites as outlined.
    ```bash
    sudo apt-get update
    sudo apt-get install build-essential gfortran git cmake autoconf automake git python3-distutils libpng-dev libtool clang-format pkg-config openssl-dev
    ```

3. Applicable if using CLion with WSL toolchain (suggested). The version of CMake fetched by Ubuntu WSL's apt is no longer supported by CLion, nor does CLion support the latest version of CMake (3.22.2 as of 3/3/22).

* Download [cmake-3.21.5.tar.gz](https://github.com/UBCHREST/ablate/files/8178646/cmake-3.21.5.tar.gz) to the Windows download folder.

* Copy the file into the WSL home folder using: `cp /mnt/c/Users/<username>/Downloads/cmake-3.21.5.tar.gz home/<username>/`

* Extract the file: `tar -zxvf cmake-3.21.5.tar.gz`

* Edit it's folder: `cd cmake-3.21.5`

* Compile and install, this may take some time: `./bootstrap`

* Run when prompted: `make`

* Run when prompted: `sudo make install`

* Check which version of CMake is installed on WSL: `cmake --version`


4. In the Ubuntu terminal configure and built PETSc. This will build PETSc in the linux file system.
  - Clone PETSc ```git clone https://gitlab.com/petsc/petsc.git ```
     - To checkout a specific version or commit ```git checkout main``` 
     - The latest version of PETSc that has been tested against ABLATE is listed on [ablate.dev](https://ablate.dev/#status)

* Note that before configuring PETSc, some additional dependencies may need to be installed specifically for WSL.

`sudo apt-get install software-properties-common`

`sudo apt-get install libtool autoconf automake gfortran gdebi`

`sudo apt-get install gcc-multilib libxi-dev libxmu-dev libxmu-headers`

`sudo apt-get install libx11-dev mesa-common-dev libglu1-mesa-dev`

`sudo apt-get install libfontconfig1-dev`

`sudo apt-get install libfreetype6 libfreetype6-dev`

`sudo apt-get install tcl tcl-dev tk tk-dev`

  - When running the `./configure` command, be sure to add the **`--download-cmake`** option. This ensures that `./configure` uses the latest available version of CMake in the configuration.

  - Configure PETSc with the following options from the petsc directory to build the debug configuration.   Run the following make command.
     
       ```bash
       # Configure debug PETSc
       ./configure PETSC_ARCH=arch-ablate-debug --download-mpich --download-fblaslapack --download-ctetgen --download-tetgen \
            --download-egads --download-fftw --download-hdf5 --download-metis \
            --download-ml --download-mumps --download-netcdf --download-p4est \
            --download-parmetis --download-pnetcdf --download-scalapack \
            --download-slepc --download-suitesparse --download-superlu_dist \
            --download-triangle --with-slepc --download-zlib --with-libpng --download-kokkos --download-opencascade
    
       # Follow the on screen directions to make PETSc
       ```

* If the configure fails for any reason, you may reset the configuration using: `sudo rm -r arch-ablate-debug`

* When the configure completes, run as prompted: `make PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-debug all`

* Run as prompted: make `PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-debug check`

  - Configure PETSc with the following options from the petsc directory to build the release configuration.  Run the following make command.
       ```bash   
       # Configure opt PETSc
       ./configure PETSC_ARCH=arch-ablate-opt --download-mpich --download-fblaslapack --download-ctetgen --download-tetgen \
            --download-egads --download-fftw --download-hdf5 --download-metis \
            --download-ml --download-mumps --download-netcdf --download-p4est \
            --download-parmetis --download-pnetcdf --download-scalapack \
            --download-slepc --download-suitesparse --download-superlu_dist \
            --download-triangle --with-slepc --download-zlib --with-libpng --download-kokkos --download-opencascade --with-debugging=0 
    
       # Follow the on screen directions to make PETSc
       ```

* If the configure fails for any reason, you may reset the configuration using: `sudo rm -r arch-ablate-opt`

* When the configure completes, run as prompted:

`make PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-debug all`

`make PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-opt all`

* Run as prompted: `make PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-opt check`

5. Set up the environmental variables so that ABLATE can locate PETSc. The PETSC_DIR path should be the path to the downloaded PETSc files.  This value is reported in the output of the configure command.
    ```bash
    # Add the following environment variables where PETSC_DIR and PETSC_ARCH are replaced with specified values from the configure command.  In wsl this means putting the following in the ~/.bashrc hidden file.

    export PETSC_DIR="/home/<username>/petsc"
    export PETSC_ARCH="arch-ablate-debug" # arch-ablate-debug or arch-ablate-opt
    export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
    
    # Include the bin directory to access mpi commands
    export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"
    ```
   Specify either the arch-ablate-opt or arch-ablate-debug for PETSC_ARCH depending on what you are running.  If you are developing new capabilities you may want to specify debug.  If you are running large simulations specify opt. This can be changed at any time (may require restarting the terminal/IDE/CLion).

6. Install CLion in WSL from source.

* Download [CLion-2022.1](https://www.jetbrains.com/clion/download/#section=linux) into the Windows Downloads folder.

* Copy the file into the WSL home folder using: `cp /mnt/c/Users/<username>/Downloads/CLion-2021.3.3.tar.gz home/<username>/`

* Extract the file: `tar -zxvf CLion-2022.1.tar.gz -C /opt/`

*Run Clion from the command line using: `sh /opt/clion-2022.1/bin/clion.sh`
        