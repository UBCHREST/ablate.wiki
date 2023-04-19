
## Install System Specific Dependencies
1. Install macOS Development Tools.  This can be done one of two ways:
   - Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835) using the Mac AppStore
   - Using the terminal, install the command line tools and accept the license
       ```bash
       sudo xcode-select --install 
       ```
2. It is recommended to use a package manager to install other prerequisites.  The following directions will assume [Homebrew](https://brew.sh) has been installed, but alternative methods could be used.
3. Install prerequisites
  ```bash
  brew install cmake autoconf automake libtool libpng gfortran pkg-config clang-format
  ```

## Install PETSc
PETSc can be built in two primary configurations, optimized/release and debug.  In short, the debug build makes it easier to debug but is slower.  The release/optimized build is faster to execute.  Microsoft provides a more detailed overview of the [differences](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-set-debug-and-release-configurations). The framework requires that PETSc be configured and built with additional options/modules.  Detailed instructions for installing PETSc are available at [petsc.org](https://petsc.org/release/install/), but an abbreviated guide is provided for convenience.  Check [petsc.org](https://petsc.org/release/install/) for additional configuration and compiler flags specific to your system.  
1. Clone PETSc ```git clone https://gitlab.com/petsc/petsc.git ```
    - To checkout a specific version or commit ```git checkout main``` 
    - The latest version of PETSc that has been tested against ABLATE is listed on [ablate.dev](https://ablate.dev/#status)
2. Configure PETSc to be built in both debug and optimized configurations
   1. Configure PETSc with the following options from the petsc directory to build the debug configuration.  Visit the [ABLATE wiki](https://github.com/UBCHREST/ablate/wiki) for OS specific commands.  Run the following make command.
       ```bash
       # Configure debug PETSc
       ./configure PETSC_ARCH=arch-ablate-debug --with-debugging=1 --download-mpich --download-mpich-configure-arguments=--disable-two-level-namespace --download-ctetgen  --download-tetgen  --download-egads --download-fftw --download-hdf5 --download-metis --download-ml --download-mumps --download-p4est --download-parmetis --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle --with-slepc --download-zlib  --download-libpng --download-opencascade --download-kokkos

       # **OR** Configure debug PETSc with -fsanitize=address
       ./configure PETSC_ARCH=arch-ablate-debug --with-debugging=1 --download-mpich --download-mpich-configure-arguments=--disable-two-level-namespace --download-ctetgen  --download-tetgen  --download-egads --download-fftw --download-hdf5 --download-metis --download-ml --download-mumps --download-p4est --download-parmetis --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle --with-slepc --download-zlib  --download-libpng --download-opencascade --download-kokkos COPTFLAGS="-Wall -Wwrite-strings -Wno-unknown-pragmas -fstack-protector -fno-stack-check -Qunused-arguments -fvisibility=hidden -g3 -O0 -fsanitize=address" CXXOPTFLAGS="-Wall -Wwrite-strings -Wno-strict-aliasing -Wno-unknown-pragmas -fstack-protector -fno-stack-check -fvisibility=hidden -g -O0  -std=gnu++17 -fsanitize=address"


       # Follow the on screen directions to make PETSc
       ```

   2. Configure PETSc with the following options from the petsc directory to build the release configuration.  Run the following make command.
       ```bash   
       # Configure opt PETSc
		./configure PETSC_ARCH=arch-ablate-opt  --with-debugging=0  --download-mpich --download-mpich-configure-arguments=--disable-two-level-namespace --download-ctetgen  --download-tetgen --download-egads --download-fftw --download-hdf5 --download-metis --download-ml --download-mumps --download-p4est --download-parmetis --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist  --download-triangle --with-slepc --download-zlib  --download-libpng  --download-opencascade --download-kokkos

       # **OR** Configure opt PETSc with  -fsanitize=address
		./configure PETSC_ARCH=arch-ablate-opt  --with-debugging=0  --download-mpich --download-mpich-configure-arguments=--disable-two-level-namespace --download-ctetgen  --download-tetgen --download-egads --download-fftw --download-hdf5 --download-metis --download-ml --download-mumps --download-p4est --download-parmetis --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist  --download-triangle --with-slepc --download-zlib  --download-libpng  --download-opencascade --download-kokkos COPTFLAGS="-Wall -Wwrite-strings -Wno-unknown-pragmas -fstack-protector -fno-stack-check -Qunused-arguments -fvisibility=hidden -g -O3 -O0 -fsanitize=address" CXXOPTFLAGS="-Wall -Wwrite-strings -Wno-strict-aliasing -Wno-unknown-pragmas -fstack-protector -fno-stack-check -fvisibility=hidden -g -O3  -std=gnu++17 -fsanitize=address"

       # Follow the on screen directions to make PETSc
       ```
3. Set up the environmental variables so that ABLATE can locate PETSc. The PETSC_DIR path should be the path to the downloaded PETSc files.  This value is reported in the output of the configure command.
    ```bash
    # Add the following environment variables where PETSC_DIR and PETSC_ARCH are replaced with specified values from the configure command.  On macOS this means putting the following in the ~/.zshrc or ~/.bashrc hidden file (depending on version).

    export PETSC_DIR="/path/to/petsc-install"
    ```
## Install TensorFlow (Optional)
Some packages in ABLATE require that [TensorFlow](https://www.tensorflow.org) be available, specially the c library must be available.  For most systems this is available as a [download](https://www.tensorflow.org/install/lang_c), but can be build from source when not available (such as m1 macOS).  Follow the directions [Build from source](https://www.tensorflow.org/install/source) and [Install TensorFlow for C](https://www.tensorflow.org/install/lang_c) for step-by-step directions.  Specific condition should be paid to python and the python environment.  On macOS follow the [Getting Started](https://developer.apple.com/metal/tensorflow-plugin/) directions to setup the environment and make sure to install full Xcode.

When building tensor flow you may have to specify the macOS SDK Version like the following (depending upon installed version)
```
bazel build --macos_sdk_version=13.3 //tensorflow/tools/lib_package:libtensorflow
```

Once TensorFlow is installed ablate must be reconfigured using cmake with the ```TENSORFLOW_DIR=/path/to/tensor/flow``` option.  The directory should be the directory with the include and library directories.  This can be set as an environmental variable (.bashrc, .profile, .zshrc, .etc) or passed to cmake configure directly ```-DENSORFLOW_DIR=/path/to/tensor/flow```. 

## Build ABLATE
Follow the step-by-step guide on [ablate.dev/content/installation/LocalInstall](https://ablate.dev/content/installation/LocalInstall) to download, configure, and build ABLATE locally. 