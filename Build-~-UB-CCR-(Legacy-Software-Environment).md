
The University at Buffalo Center for Computational Research [(CCR)](http://www.buffalo.edu/ccr.html) is UB's Supercomputing center. The following are useful links to get started at CCR:

* [CCR Getting Started](http://www.buffalo.edu/ccr/support/getting-started.html)
* [CCR Knowledge Base](https://ubccr.freshdesk.com/support/home)
* [CCR OnDemand](https://ondemand.ccr.buffalo.edu) - an integrated, single access point for all of your HPC resources
* [CCR Coldfront](https://coldfront.ccr.buffalo.edu) - resource allocation management tool built

## Notes:

1. These directions assume that you have access to the CHREST project spaces on CCR.

2. The Old Module System [Legacy Software Environment](https://docs.ccr.buffalo.edu/en/latest/software/modules/) is deprecated.  The new environment is encouraged. 

## Building PETSc and ABLATE using GCC (Old module system)
1. ssh onto CCR and request node
  ```bash 
  ssh USERNAME@vortex.ccr.buffalo.edu
  ```

2. Load the required modules
  ```bash
  module load intel/20.2
  module load intel-mpi/2020.2
  module load gcc/11.2.0
  module load cmake/3.22.3
  module load valgrind/3.14.0
  module load gdb/7.8
  export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so
  ```

3. Clone PETSc
  ```bash
  # CD into the CHREST project space.  You may need to create a user specific directory
  cd /projects/academic/chrest/USERNAME

  # Clone petsc in this directory
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  ```

4. Configure/Build PETSc
  ```bash
  ./configure --with-debugging=0 --PETSC_ARCH=arch-ablate-opt --download-ctetgen  --download-tetgen --download-egads --download-metis --download-mumps --download-netcdf --download-p4est --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle  --download-hdf5 --with-gdb --with-libpng --download-zlib --download-opencascade  --download-kokkos --with-64-bit-indices=1 --download-kokkos-commit=3.7.01

  #Build PETSc following on screen directions
  ```

6. Clone ABLATE
  ```bash
  # CD into the CHREST project space.
  cd /projects/academic/chrest/USERNAME

  git clone https://github.com/USERNAME/ablate.git
  ``` 

7. Configure and Build ABLATE
  ```bash
  # Create and move into an ablateOpt build directory
  mkdir /projects/academic/chrest/USERNAME/ablateOpt
  cd /projects/academic/chrest/USERNAME/ablateOpt

  # Every time ablate is built export the environment
  export PETSC_DIR=/projects/academic/chrest/USERNAME/petsc  
  export PETSC_ARCH=arch-ablate-opt
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  

  # configure ablate
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate 

  # build ablate
  make -j 
  
  ```

## Building PETSc and ABLATE using GCC (New module system)
1. ssh onto CCR and request node
  ```bash 
  ssh USERNAME@vortex.ccr.buffalo.edu
  ```

2. Log into a Compile Node
  ```bash
  ssh compile
  ```

3. Load the required modules
  ```bash
  module load foss
  module load cmake
  export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so
  ```

4. Clone PETSc
  ```bash
  # CD into the CHREST project space.  You may need to create a user specific directory
  cd /projects/academic/chrest/USERNAME

  # Clone petsc in this directory
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  ```

5. Configure/Build PETSc
  ```bash
  ./configure --with-debugging=0 --PETSC_ARCH=arch-ablate-opt --download-ctetgen  --download-tetgen --download-egads --download-metis --download-mumps --download-netcdf --download-p4est --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle  --download-hdf5 --with-gdb --with-libpng --download-zlib --download-opencascade  --download-kokkos --with-64-bit-indices=1 --download-kokkos-commit=3.7.01

  #Build PETSc following on screen directions
  ```

6. Clone ABLATE
  ```bash
  # CD into the CHREST project space.
  cd /projects/academic/chrest/USERNAME

  git clone https://github.com/USERNAME/ablate.git
  ``` 

7. Configure and Build ABLATE
  ```bash
  # Create and move into an ablateOpt build directory
  mkdir /projects/academic/chrest/USERNAME/ablateOpt
  cd /projects/academic/chrest/USERNAME/ablateOpt

  # Every time ablate is built export the environment
  export PETSC_DIR=/projects/academic/chrest/USERNAME/petsc  
  export PETSC_ARCH=arch-ablate-opt
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  

  # configure ablate
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate 

  # build ablate
  make -j 
  
  ```


## Building PETSc and ABLATE using GCC and CUDA (Old module system)
1. ssh onto CCR and request a GPU node
  ```bash 
  ssh USERNAME@vortex.ccr.buffalo.edu
  
  salloc --qos=supporters --partition=general-compute   --job-name "InteractiveJob" --nodes=1 -C V100 --time=04:00:00  --gres-flags=disable-binding --exclusive
  ```

2. Load the required modules
  ```bash
  module load intel/20.2
  module load intel-mpi/2020.2
  module load gcc/10.2.0 
  module load cuda/11.3.1 
  module load cmake/3.22.3
  export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so
  ```

3. Clone PETSc
  ```bash
  # CD into the CHREST project space.  You may need to create a user specific directory
  cd /projects/academic/chrest/USERNAME

  # Clone petsc in this directory
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  ```

4. Configure/Build PETSc
  ```bash
    ./configure --with-debugging=0 --PETSC_ARCH=arch-ablate-opt-gpu --download-ctetgen  --download-tetgen --download-egads --download-metis --download-mumps --download-netcdf --download-p4est --download-parmetis --download-pnetcdf --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle  --download-hdf5 --with-gdb --with-libpng --download-zlib --download-opencascade  --with-cuda --with-cuda-arch=70  --download-kokkos --with-64-bit-indices=1 --download-kokkos-commit=3.7.01 --with-cxx-dialect=17

  #Build PETSc following on screen directions
  ```

5. Update NVCC_Wrapper
   Update the nvcc_wraper ```/projects/academic/chrest/USERNAME/petsc/arch-ablate-opt-gpu/bin/nvcc_wrapper``` with the correct gpu arch such that ```default_arch="sm_70"```

6. Clone ABLATE
  ```bash
  # CD into the CHREST project space.
  cd /projects/academic/chrest/USERNAME

  git clone https://github.com/USERNAME/ablate.git
  ``` 

7. Make ABLATE Build Directory
  ```bash
  # Create and move into an ablateOpt build directory
  mkdir /projects/academic/chrest/USERNAME/ablateOpt
  cd /projects/academic/chrest/USERNAME/ablateOpt
  ```

8. Configure and Build ABLATE
  ```bash

  # Every time ablate is built export the environment
  export PETSC_DIR=/projects/academic/chrest/USERNAME/petsc  
  export PETSC_ARCH=arch-ablate-opt-gpu
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  

  # configure ablate
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate 

  # build ablate
  cmake --build . -j -t ablate unitTests integrationTests
  
  ```

## Submitting Jobs to CCR
CCR uses SLURM for scheduling and therefore job scripts specify the job. Details about [SLURM Commands](https://ubccr.freshdesk.com/support/solutions/articles/5000686927) and [Submitting a SLURM Job Script](https://ubccr.freshdesk.com/support/solutions/articles/5000688140-submitting-a-slurm-job-script) are provided by CCR. The following example script runs all tests of ablate. Save the script and update the ablatePath. Submit the job via the terminal command
  ```bash
  sbatch ablateTest.sbatch
  ```
Any input files should be placed in scratch `/panasas/scratch/grp-chrest/USERNAME` to allow parallel read/write access.

##### Script to run all framework tests (ablateTest.sbatch)

```bash
#!/bin/sh
#SBATCH --partition=general-compute --qos=general-compute
#SBATCH --time=00:15:00
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=2
##SBATCH --constraint=IB
#SBATCH --mem=3000
#SBATCH --job-name="ablate_framework_test"
#SBATCH --output=ablate_framework_test-srun.out
#SBATCH --mail-user=yourName@buffalo.edu
#SBATCH --mail-type=ALL

# Print the current environment
echo "SLURM_JOBID="$SLURM_JOBID
echo "SLURM_JOB_NODELIST"=$SLURM_JOB_NODELIST
echo "SLURM_NNODES"=$SLURM_NNODES
echo "SLURMTMPDIR="$SLURMTMPDIR

echo "working directory = "$SLURM_SUBMIT_DIR

# Load the required modules. 
module load intel/20.2
module load intel-mpi/2020.2
module load gcc/11.2.0
module load cmake/3.22.3
module load valgrind/3.14.0
module load gdb/7.8

# setup petsc
export PETSC_DIR=/projects/academic/chrest/USERNAME/petsc  
export PETSC_ARCH=arch-ablate-opt
export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  

# The initial srun will trigger the SLURM prologue on the compute nodes.
NPROCS=`srun --nodes=${SLURM_NNODES} bash -c 'hostname' |wc -l`
echo NPROCS=$NPROCS

# The PMI library is necessary for srun
export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so

# Tell the tests what mpi command to use
export TEST_MPI_COMMAND=srun

# change to your build directory, either debug or release
cd /projects/academic/chrest/USERNAME/ablateOpt
echo "current directory ="$PWD

# Run all tests
ctest
```

##### Example Script to run ABLATE with input
 ```bash
#!/bin/bash
#SBATCH --partition=debug --qos=debug
#SBATCH --time=1:00:00
#SBATCH --nodes=1
#SBATCH --job-name="exampleAblate"
#SBATCH --mail-user=USER@buffalo.edu
#SBATCH --mail-type=END

# Print the current environment
echo "SLURM_JOBID="$SLURM_JOBID
echo "SLURM_JOB_NODELIST"=$SLURM_JOB_NODELIST
echo "SLURM_NNODES"=$SLURM_NNODES
echo "SLURMTMPDIR="$SLURMTMPDIR

echo "working directory = "$SLURM_SUBMIT_DIR

# Load the required modules
module load intel/20.2
module load intel-mpi/2020.2
module load gcc/11.2.0
module load cmake/3.22.3
module load valgrind/3.14.0
module load gdb/7.8

# The initial srun will trigger the SLURM prologue on the compute nodes.
NPROCS=`srun --nodes=${SLURM_NNODES} bash -c 'hostname' |wc -l`
echo NPROCS=$NPROCS

# The PMI library is necessary for srun
export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so

# setup petsc
export PETSC_DIR=/projects/academic/chrest/mtmcgurn/petsc  
export PETSC_ARCH=arch-ablate-opt
export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  

# Make a temp directory so that tchem has a place to vomit its files
mkdir tmp_$SLURM_JOBID
cd tmp_$SLURM_JOBID

# Run ABLATE with Input
echo "Start Time " `date +%s`
srun -n $NPROCS  ablate --input /panasas/scratch/grp-chrest/example.yaml -yaml::environment::title example_$SLURM_JOBID

echo "End Time " `date +%s`
```
