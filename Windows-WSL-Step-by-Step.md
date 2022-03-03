# WSL & Ablate Step-By-Step

1. Install WSL Ubuntu following the directions provided by [Microsoft](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

2. Applicable if using CLion with WSL toolchain (suggested). The version of CMake fetched by Ubuntu WSL's apt is no longer supported by CLion, nor does CLion support the latest version of CMake (3.22.2 as of 3/3/22).

2 a. Download [cmake-3.21.5.tar.gz](https://github.com/UBCHREST/ablate/files/8178646/cmake-3.21.5.tar.gz) to the Windows download folder.

2 b. Copy the file into the WSL home folder using: `cp /mnt/c/Users/<username>/Downloads/cmake-3.21.5.tar.gz home/<username>/`

2 c. Extract the file: `tar -zxvf cmake-3.20.0.tar.gz`

2 d. Edit it's folder: `cd cmake-3.20.0`

2 e. Compile and install, this may take some time: `./bootstrap`

2 f. Run when prompted: `make`

2 g. Run when prompted: `sudo make install`

2 h. Check which version of CMake is installed on WSL: `cmake --version`


3. Once installed open the Ubuntu terminal and install perquisites as outlined in the Windows Section of [ablate.dev documentation](https://ablate.dev/content/development/InstallingDependencies.html).

3a. Note that before configuring PETSc, some additional dependencies may need to be installed specifically for WSL.

`sudo apt-get install software-properties-common`

`sudo apt-get install libtool autoconf automake gfortran gdebi`

`sudo apt-get install gcc-multilib libxi-dev libxmu-dev libxmu-headers`

`sudo apt-get install libx11-dev mesa-common-dev libglu1-mesa-dev`

`sudo apt-get install libfontconfig1-dev`

`sudo apt-get install libfreetype6 libfreetype6-dev`

`sudo apt-get install tcl tcl-dev tk tk-dev`


4. In the Ubuntu terminal configure and built PETSc according to the [ablate.dev documentation](https://ablate.dev/content/development/InstallingDependencies.html).  This will build PETSc in the linux file system.

4a. When running the `./configure` command, be sure to add the **`--download-cmake`** option. This ensures that `./configure` uses the latest available version of CMake in the configuration.

4b. If the configure fails for any reason, you may reset the configuration using: `sudo rm -r arch-ablate-opt`

4c. When the configure completes, run as prompted: make PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-opt all


5. Update the the hidden file in the linux file system (~/.bashrc) to include the exports outlined in step 3 of the documentation. This will add the required environmental variables to the linux sub system.

5a. In the home folder (~/), edit the `.bashrc` file: `sudo vim .bashrc`

5b. Add the following lines to the `.bashrc`, being sure that the installation path is correctly identified:

`export PETSC_DIR="/home/<username>/petsc"

 export PETSC_ARCH="arch-ablate-opt"

 export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"

 export PATH="${/home/<username>/petsc}/${arch-ablate-opt}/bin:$PATH"`


6. ToBeContinued...
 
        