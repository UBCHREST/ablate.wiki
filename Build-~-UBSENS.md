## Setup Environment
On the SENS machine select where you would like to install ablate and it's dependencies. This cannot be in your home directory but in a large local data disk (such as `/data1/shared/username`).  This chosen path will be referred to as `/DATA/PATH/` in the directions and must be replaced when running commands.

1. Create `/DATA/PATH/` if it does not exist.

## Install PETSc
PETSc can be built in two primary configurations, optimized/release and debug.  In short, the debug build makes it easier to debug but is slower.  The release/optimized build is faster to execute.  Microsoft provides a more detailed overview of the [differences](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-set-debug-and-release-configurations). The framework requires that PETSc be configured and built with additional options/modules.  Detailed instructions for installing PETSc are available at [petsc.org](https://petsc.org/release/install/), but an abbreviated guide is provided for convenience.  Check [petsc.org](https://petsc.org/release/install/) for additional configuration and compiler flags specific to your system.  
1. Clone PETSc ```git clone https://gitlab.com/petsc/petsc.git ``` into `/DATA/PATH/`
    - To checkout a specific version or commit ```git checkout main``` 
    - The latest version of PETSc that has been tested against ABLATE is listed on [ablate.dev](https://ablate.dev/#status)
2. Configure PETSc to be built in both debug and optimized configurations
   1. Configure PETSc with the following options from the petsc directory to build the debug configuration.  Visit the [ABLATE wiki](https://github.com/UBCHREST/ablate/wiki) for OS specific commands.  Run the following make command.
       ```bash
       # Configure debug PETSc
       ./configure PETSC_ARCH=arch-ablate-debug --download-mpich --download-fblaslapack --download-ctetgen --download-tetgen \
            --download-egads --download-fftw --download-hdf5 --download-metis \
            --download-ml --download-mumps --download-p4est \
            --download-parmetis --download-scalapack \
            --download-slepc --download-suitesparse --download-superlu_dist \
            --download-triangle --with-slepc --download-zlib --with-libpng --download-opencascade --download-cmake --download-kokkos --download-kokkos-commit=3.7.01
    
       # Follow the on screen directions to make PETSc
       ```
   To build with ASAN
      ```bash
       # Configure debug PETSc
       ./configure PETSC_ARCH=arch-ablate-debug COPTFLAGS="-g3 -O0 -fsanitize=address" CXXOPTFLAGS="-g -O0 -fsanitize=address" --download-mpich --download-fblaslapack --download-ctetgen --download-tetgen \
            --download-egads --download-fftw --download-hdf5 --download-metis \
            --download-ml --download-mumps --download-p4est \
            --download-parmetis --download-scalapack \
            --download-slepc --download-suitesparse --download-superlu_dist \
            --download-triangle --with-slepc --download-zlib --with-libpng --download-opencascade --download-cmake --download-kokkos --download-kokkos-commit=3.7.01
      ```


   2. Configure PETSc with the following options from the petsc directory to build the release configuration.  Run the following make command.
       ```bash   
       # Configure opt PETSc
       ./configure PETSC_ARCH=arch-ablate-opt --download-mpich --download-fblaslapack --download-ctetgen --download-tetgen \
            --download-egads --download-fftw --download-hdf5 --download-metis \
            --download-ml --download-mumps --download-p4est \
            --download-parmetis --download-scalapack \
            --download-slepc --download-suitesparse --download-superlu_dist \
            --download-triangle --with-slepc --download-zlib --with-libpng --download-opencascade --download-cmake --download-kokkos --with-debugging=0 --download-kokkos-commit=3.7.01
    
       # Follow the on screen directions to make PETSc
       ```
3. Set up the environmental variables so that ABLATE can locate PETSc. The PETSC_DIR path should be the path to the downloaded PETSc files.  This value is reported in the output of the configure command.
    ```bash
    # Add the following environment variables where PETSC_DIR and PETSC_ARCH are replaced with specified values from the configure command.  On most Linux versions add the following to the ~/.bashrc file.

    export PETSC_DIR="/path/to/petsc-install"
   
    ```
   Specify either the arch-ablate-opt or arch-ablate-debug for PETSC_ARCH depending on what you are running.  If you are developing new capabilities you may want to specify debug.  If you are running large simulations specify opt. This can be changed at any time (may require restarting the terminal/IDE/CLion).

## Install TensorFlow (Optional)
Some packages in ABLATE require that [TensorFlow](https://www.tensorflow.org) be available, specially the c library must be available.  For most systems this is available as a [download](https://www.tensorflow.org/install/lang_c), but can be build from source when not available (such as m1 macOS).  Follow the directions [Build from source](https://www.tensorflow.org/install/source) and [Install TensorFlow for C](https://www.tensorflow.org/install/lang_c) for step-by-step directions.  Specific condition should be paid to python and the python environment.  On macOS [virtualenv](https://virtualenv.pypa.io/en/latest/index.html) been shown to work.

Once TensorFlow is installed ablate must be reconfigured using cmake with the ```TENSORFLOW_DIR=/path/to/tensor/flow``` option.  The directory should be the directory with the include and library directories.  This can be set as an environmental variable (.bashrc, .profile, .zshrc, .etc) or passed to cmake configure directly ```-DENSORFLOW_DIR=/path/to/tensor/flow```. 

## Using CLion over SSH
This step-by-step guide can be used instead of the [general guide](https://ablate.dev/content/installation/LocalInstall.html)

1. On the remote computer create the development environment.
    - Create a clion directory `mkdir /DATA/PATH/clion`
    - Clone your fork of ablate `git clone git@github.com:USERNAME/ablate.git /DATA/PATH/ablate`
2. Download and Install [CLion](https://www.jetbrains.com/clion/). Windows users can install the native Windows version of CLion.
3. Open CLion and under the welcome windows select `Remote Development > SSH`. 
    <img width="443" alt="image" src="https://user-images.githubusercontent.com/75279702/175662992-ca48fe46-ace4-4482-9cae-5c64b2e401a4.png">
4. Enter your username/password and machine information. You may have to specify the path to your private key.  Select `Check Connection and Continue`
5. The choose IDE and Project dialog box will open. 
    - Select the latest CLion version under `IDE version:`
    - Select `Other options...` and chosen `Select install path`. 
    - Specify the Install and project paths as shown:
        <img width="310" alt="image" src="https://user-images.githubusercontent.com/75279702/175664187-c303617c-7687-44d7-9e15-ed25a5f6ae33.png">
    - `Download and install IDE.`
6. Steps 1-5 only need to be performed once.  To connect to the remote project, select the machine under `Remote Development > SSH`
7. Continue with step 4 on [ablate.dev Building ABLATE Locally](https://ablate.dev/content/installation/LocalInstall.html#downloading-and-building-with-clion-with-installed-dependencies)