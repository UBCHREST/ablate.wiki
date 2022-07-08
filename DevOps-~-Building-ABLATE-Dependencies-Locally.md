When testing for PETSc or other dependencies api changes it is often useful to build the docker dependency file locally for testing. 

1. Install [docker](https://www.docker.com) locally.
2. Building Petsc-Docker
   1. Clone [petcs-docker](https://github.com/UBCHREST/petsc-docker)
   2. From cloned pets-docker directory build the petsc-docker image
   ```bash
   docker build . --file Dockerfile --tag=petsc-build
   ```
   3. The following build arguments can be set when building using the ```--build-arg argument_name=value```

   | Build Argument | Description | Example Values |
   | --- | ----------- | ----------- |
   | PETSC_BUILD_COMMIT | the branch/commit of PETSc to build | main,099c1ef3aaa |   
   | CC | c complier | gcc,clang |
   | CXX | c++ complier | g++,clang++ |
   | Index64Bit | enables [–with-64-bit-indices](https://petsc.org/main/docs/manualpages/Sys/PetscInt/) flag in PETSc | 0,1 |
3. Build ABLATE Dependency Image   