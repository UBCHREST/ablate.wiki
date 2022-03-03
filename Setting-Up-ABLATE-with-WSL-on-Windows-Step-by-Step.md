# WSL & Ablate Step-By-Step

1. Install WSL Ubuntu following the directions provided by [Microsoft](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

2. Applicable if using CLion with WSL toolchain (suggested). The version of CMake fetched by Ubuntu WSL's apt is no longer supported by CLion, nor does CLion support the latest version of CMake (3.22.2 as of 3/3/22).

* Download [cmake-3.21.5.tar.gz](https://github.com/UBCHREST/ablate/files/8178646/cmake-3.21.5.tar.gz) to the Windows download folder.

* Copy the file into the WSL home folder using: `cp /mnt/c/Users/<username>/Downloads/cmake-3.21.5.tar.gz home/<username>/`

* Extract the file: `tar -zxvf cmake-3.20.0.tar.gz`

* Edit it's folder: `cd cmake-3.20.0`

* Compile and install, this may take some time: `./bootstrap`

* Run when prompted: `make`

* Run when prompted: `sudo make install`

* Check which version of CMake is installed on WSL: `cmake --version`


3. Once installed open the Ubuntu terminal and install perquisites as outlined in the Windows Section of [ablate.dev documentation](https://ablate.dev/content/development/InstallingDependencies.html).

* Note that before configuring PETSc, some additional dependencies may need to be installed specifically for WSL.

`sudo apt-get install software-properties-common`

`sudo apt-get install libtool autoconf automake gfortran gdebi`

`sudo apt-get install gcc-multilib libxi-dev libxmu-dev libxmu-headers`

`sudo apt-get install libx11-dev mesa-common-dev libglu1-mesa-dev`

`sudo apt-get install libfontconfig1-dev`

`sudo apt-get install libfreetype6 libfreetype6-dev`

`sudo apt-get install tcl tcl-dev tk tk-dev`


4. In the Ubuntu terminal configure and built PETSc according to the [ablate.dev documentation](https://ablate.dev/content/development/InstallingDependencies.html).  This will build PETSc in the linux file system.

* When running the `./configure` command, be sure to add the **`--download-cmake`** option. This ensures that `./configure` uses the latest available version of CMake in the configuration.

* If the configure fails for any reason, you may reset the configuration using: `sudo rm -r arch-ablate-opt`

* When the configure completes, run as prompted: make PETSC_DIR=/home/<username>/petsc PETSC_ARCH=arch-ablate-opt all

* Run as prompted: `make PETSC_DIR=/home/owen/petsc PETSC_ARCH=arch-ablate-opt check`


5. Update the the hidden file in the linux file system (~/.bashrc) to include the exports outlined in step 3 of the documentation. This will add the required environmental variables to the linux sub system.

* In the home folder (~/), edit the `.bashrc` file: `sudo vim .bashrc`

* Add the following lines to the `.bashrc`, being sure that the installation path is correctly identified:

`export PETSC_DIR="/home/<username>/petsc"`

 `export PETSC_ARCH="arch-ablate-opt"`

 `export PKG_CONFIG_PATH="${/home/<username>/petsc}/${arch-ablate-opt}/lib/pkgconfig:$PKG_CONFIG_PATH"`

 `export PATH="${/home/<username>/petsc}/${arch-ablate-opt}/bin:$PATH"`

* Save and exit vim by hitting esc and enter: `:wq`


6. To Be Continued...
 
        