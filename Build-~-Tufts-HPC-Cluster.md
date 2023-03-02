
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
