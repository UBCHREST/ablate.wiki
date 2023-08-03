When testing for PETSc or other dependencies api changes it is often useful to build the docker dependency file locally for testing. 

1. Install docker locally using the official docker or alternative:
    - [Docker desktop](https://www.docker.com) 
    - [Colima - container runtimes on macOS (and Linux) with minimal setup](https://github.com/abiosoft/colima)

2. Build the CHREST BaseImage
   1. Clone [chrest-base-image](https://github.com/UBCHREST/chrest-base-image)
   2. From cloned chrest-base-image directory build the chrest-base-image image
   ```bash
   docker buildx build . --file Dockerfile --tag=chrest-base-image-local --load
   ```

3. Building Petsc-Docker
   1. Clone [petcs-docker](https://github.com/UBCHREST/petsc-docker)
   2. From cloned pets-docker directory build the petsc-docker image
   ```bash
   docker buildx build . --file Dockerfile --tag=petsc-build-local --build-arg CHREST_BASE_IMAGE=chrest-base-image-local --load
   ```
   3. The following build arguments can be set when building using the ```--build-arg argument_name=value```

   | Build Argument | Description | Example Values |
   | --- | ----------- | ----------- |
   | PETSC_BUILD_COMMIT | the branch/commit of PETSc to build | main,099c1ef3aaa |   
   | CC | c complier | gcc,clang |
   | CXX | c++ complier | g++,clang++ |
   | Index64Bit | enables [–with-64-bit-indices](https://petsc.org/main/docs/manualpages/Sys/PetscInt/) flag in PETSc | 0,1 |
   | DEBUGFLAGS | optional debug build flags | "-g -O0" |
   | OPTFLAGS | optional opt build flags | "-g -O" |

4. Build ABLATE Dependency Image   
   1. Within the ablate directory build the ablateDepencyFile using the new petsc-build image
   ```bash
   docker build . --file DockerDependencyFile --tag=ablate-dependencies-local --build-arg PETSC_BASE_IMAGE=petsc-build-local
   ```
5. Build and test ABLATE Test File
   1. Within the ablate directory build the AblateTestFile using the new dependency image
   ```bash
   docker build -t ablate_testing_image-local -f DockerTestFile . --build-arg ABLATE_DEPENDENCY_IMAGE=ablate-dependencies-local
   ```
   2. Run all ABLATE tests with the built image
   ```bash
   docker run --rm ablate_testing_image-local 
   ```
   3. Individual tests can be run using interactive docker mode
   ```bash
   docker run -it --rm ablate_testing_image-local /bin/bash
   ```



 