
The Tufts High-Performance Computing (HPC) Cluster is available to Tufts researchers, faculty, student, staff.  More information if available at their [documentation](https://it.tufts.edu/high-performance-computing).

## Building PETSc and ABLATE
1. ssh onto Pax and request node
  ```bash 
  ssh USERNAME@login.pax.tufts.edu  
  ```

2. This documentation will reference the DATA_DIR.  This directory should be located in your project directory such as `/cluster/tufts/GROUP/USERNAME`.  This can be set using the export command.
```bash
export DATA_DIR=/cluster/tufts/GROUP/USERNAME
```

2. Load the required modules
  ```bash
  module load BLAS/3.5.0
  module load lapack/3.5.0
  module load openmpi/2.1.2 
  module load cmake/3.23_gui
  module load valgrind/3.16.1
  module load python/3.6.0
  module load gcc/9.3.0 
  ```

3. Clone PETSc
  ```bash
  # CD into the data directory
  cd ${DATA_DIR}

  # Clone petsc in this directory
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  ```

4. Configure/Build PETSc
  ```bash
  ./configure PETSC_ARCH=arch-ablate-opt  --download-ctetgen --download-ks --download-tetgen --download-egads --download-hdf5 --download-metis --download-mumps --download-p4est --download-parmetis --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle --download-zlib --download-opencascade --with-debugging=0  --with-64-bit-indices=1 --with-mpi-compilers --download-kokkos

  #Build PETSc following on screen directions
  ```  

4. Clone ABLATE
  ```bash
  # CD into the DATA_DIR
  cd ${DATA_DIR}

  # if using the latest main branch of ablate
  git clone https://github.com/UBCHREST/ablate.git

  # or your fork
  git clone https://github.com/USERNAME/ablate.git
  ``` 

5. Configure and Build ABLATE
  ```bash
  # Create and move into an ablateOpt build directory
  mkdir ${DATA_DIR}/ablateOpt
  cd ${DATA_DIR}/ablateOpt

  # Every time ablate is built export the environment
  export PETSC_DIR=${DATA_DIR}/petsc  
  export PETSC_ARCH=arch-ablate-opt
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  
  # Include the bin directory to access mpi commands
  export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"

  # configure ablate
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate 

  # build ablate
  make
  
  ```

## Submitting Jobs to PAX
PAX uses SLURM for scheduling and therefore job scripts specify the job. Details about [SLURM Commands](https://tufts.app.box.com/v/Pax-User-Guide). The following example script runs all tests of ablate. Save the script and update the `DATA_DIR`. Submit the job via the terminal command
  ```bash
  sbatch ablateTest.sbatch
  ```

##### Script to run all framework tests (ablateTest.sbatch)

```bash
#!/bin/bash
#SBATCH -J ablateTest   #job name
#SBATCH --time=00-01:00:00  #requested time
#SBATCH -p mpi    #running on "mpi" partition/queue
#SBATCH -N 2    #1 nodes
#SBATCH	-n 20   #8 tasks total
#SBATCH -c 1
#SBATCH --mail-user=USERNAME@buffalo.edu
#SBATCH --mail-type=ALL

# Load the modules
module load BLAS/3.5.0
module load lapack/3.5.0
module load openmpi/2.1.2 
module load cmake/3.23_gui
module load valgrind/3.16.1
module load python/3.6.0
module load gcc/9.3.0 

# update the data dir
export DATA_DIR=/cluster/tufts/GROUP/USERNAME

# make petsc findable.  This needs to be run every time before ABLATE is built.
export PETSC_DIR="${DATA_DIR}/petsc" #UPDATE to the real path of petsc
export PETSC_ARCH="arch-ablate-opt" 
export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  
# Include the bin directory to access mpi commands
export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"

# change to your build directory, either debug or release
cd ${DATA_DIR}/ablateOpt
echo "current directory ="$PWD

# Run all tests
ctest
```
 
##### Example Script to run ABLATE with input
 ```bash
#!/bin/bash
#SBATCH -J ablateTest   #job name
#SBATCH --time=00-01:00:00  #requested time
#SBATCH -p mpi    #running on "mpi" partition/queue
#SBATCH -N 2    #1 nodes
#SBATCH	-n 20   #8 tasks total
#SBATCH -c 1
#SBATCH --mail-user=USERNAME@buffalo.edu
#SBATCH --mail-type=ALL

# Load the modules
module load BLAS/3.5.0
module load lapack/3.5.0
module load openmpi/2.1.2 
module load cmake/3.23_gui
module load valgrind/3.16.1
module load python/3.6.0
module load gcc/9.3.0 

#Update the path to your data directory
export DATA_DIR=/cluster/tufts/GROUP/USERNAME

# make petsc findable.  This needs to be run every time before ABLATE is built.
export PETSC_DIR="${DATA_DIR}/petsc" #UPDATE to the real path of petsc
export PETSC_ARCH="arch-ablate-opt" # arch-ablate-debug or arch-ablate-opt
export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  
# Include the bin directory to access mpi commands
export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"

# Get the input file
wget https://raw.githubusercontent.com/UBCHREST/ablate/main/tests/integrationTests/inputs/compressibleFlow/compressibleFlowVortexLodi.yaml
export INPUT_FILE=$(pwd)/compressibleFlowVortexLodi.yaml

# Make a temp directory to contain all of the files
mkdir tmp_$SLURM_JOBID
cd tmp_$SLURM_JOBID

##### Launch parallel job using srun. 
mpirun ${DATA_DIR}/ablateOpt/ablate --input $INPUT_FILE \
	-yaml::environment::title flow_$SLURM_JOBID -yaml::timestepper::domain::faces [80,80]
```
