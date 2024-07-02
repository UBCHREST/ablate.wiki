# Building PETSc and ABLATE using GCC
1. ssh onto Lassen and request node
  ```bash 
  ssh USERNAME@lassen.llnl.gov
  
  # Get on to a compute node
  #https://hpc.llnl.gov/training/tutorials/livermore-computing-psaap3-quick-start-tutorial
  lalloc 1 -q pdebug

  ```

2. Load the required modules
  ```bash
  module load cmake/3.23.1 essl gcc/10.2.1
  export CC=mpicc CXX=mpicxx FC=mpifort
  export CFLAGS='-g -O3 -mtune=native -mcpu=native'
  export FFLAGS='-g -O3 -mtune=native -mcpu=native'
  export CXXFLAGS='-g -O3 -mtune=native -mcpu=native'
  ```
3. Find the correct BLAS and Lapack libraries
  ```bash
  BLAS_LIBRARIES="${ESSLLIBDIR64}/libessl.so;${ESSLLIBDIR64}/liblapackforessl_.so;${ESSLLIBDIR64}/liblapackforessl.so;-lm;-ldl"
  BLAS_LIBRARIES_PETSC="[${ESSLLIBDIR64}/libessl.so,${ESSLLIBDIR64}/liblapackforessl_.so,${ESSLLIBDIR64}/liblapackforessl.so,-lm,-ldl]"
  ```

4.a Clone PETSc
  ```bash
  git clone https://gitlab.com/petsc/petsc.git
  cd petsc
  git checkout main
  export PETSC_DIR="$PWD"
  export PETSC_ARCH="arch-ablate-opt"
  export CMAKE_BUILD_PARALLEL_LEVEL=40
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  ```

4.b Configure/Build PETSc
  ```bash
./configure --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpif90 \
        CFLAGS=$CFLAGS FFLAGS=$FFLAGS CXXFLAGS=$CXXFLAGS \
	--with-make-np=40 \
	--with-blas-lib=$BLAS_LIBRARIES_PETSC \
	--with-lapack-lib=$BLAS_LIBRARIES_PETSC \
	--download-hdf5 \
        --with-debugging=0 --download-ctetgen --download-tetgen --download-egads \
	--download-metis --download-mumps --download-parmetis --download-scalapack \
	--download-slepc --download-suitesparse --download-superlu_dist --download-triangle \
	--download-opencascade --download-zlib --with-libpng --with-64-bit-indices=1 --download-kokkos \
        --download-kokkos-commit=3.7.01

  #Build PETSc following on screen directions
make -j40  all
  ```  

5. Clone ABLATE
  ```bash
  cd ../
  # if using the latest main branch of ablate
  # git clone https://github.com/UBCHREST/ablate.git

  # Zerork fork
  git clone https://github.com/kolosret/ablate.git
  cd ablate
  git checkout zerork_cuda
  cd ../
  ```

6. Configure and Build
  ```bash
  export ABLATE_GPU=CUDA

  # configure
  mkdir ablateOpt
  cd ablateOpt
  cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_GPU=ON -DBLAS_LIBRARIES:STRING=${BLAS_LIBRARIES} -B . -S ../ablate
  
  # make
  make -j40
  ```

7. Run Tests
  ```bash
  export TEST_MPI_COMMAND=srun
  ctest
  ``` 

8. Running simulation
This is a sample of running a provided example.  Adjust the paths/inputs for your simulation or change the pool.  Jobs limits can be found by entering the `news job.lim.quartz` command on quartz.

```bash
#!/bin/bash
#### See https://hpc.llnl.gov/training/tutorials/slurm-and-moab#LC

##### These lines are for Slurm
#SBATCH -N 1
#SBATCH -J ablateTest
#SBATCH -t 00:60:00
#SBATCH -p pdebug
#SBATCH --mail-type=ALL
#SBATCH -A sunyb

##### Load Required modules
# gcc
module load mkl/2019.0
module load valgrind/3.16.1
module load gcc/10.2.1
module load  cmake/3.21.1 

# Load PETSC ENV
export PETSC_DIR="/g/g15/USERNAME/petsc"
export PETSC_ARCH="arch-ablate-opt-gcc" # arch-ablate-debug or arch-ablate-opt
export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  
# Include the bin directory to access mpi commands
export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"

# Get the input file
wget https://raw.githubusercontent.com/UBCHREST/ablate/main/tests/integrationTests/inputs/compressibleFlow/compressibleFlowVortexLodi.yaml
export INPUT_FILE=$(pwd)/compressibleFlowVortexLodi.yaml

# Make a temp directory so that tchem has a place to vomit its files
mkdir tmp_$SLURM_JOBID
cd tmp_$SLURM_JOBID

##### Launch parallel job using srun.  The number of processes should be at most 36*nodes
srun -n36 ~/ablateOpt/ablate --input $INPUT_FILE \
	-yaml::environment::title flow_$SLURM_JOBID -yaml::timestepper::domain::faces [80,80]
	
echo 'Done'
```

# Visualizing with VisIt
The best way to visualize ABLATE results on Quartz is with the LLNL virtual server and VisIt.
1. Setup your local VNC client and connect to the vnc sever following these [directions](https://hpc.llnl.gov/software/visualization-software/vnc-realvnc).

2. Once connected, in your VNC client open the Linux terminal and ssh onto quartz 
```bash
ssh -X quartz.llnl.gov
```

3. Once connected to quartz open visit using the commands `/usr/gapps/visit/bin/visit`. Using a `-v` flag followed by a version number will allow selection from a few installed version of VisIt. Available VisIt versions are listed by their version number within the `/usr/gapps/visit/bin/visit` directory. A sample version selection is shown below. After launching, follow the on-screen directions to select a queue.  Additional details can be found in [LLNL's VisIt Documentation](https://hpc.llnl.gov/software/visualization-software/visit)

```bash
/usr/gapps/visit/bin/visit -v 3.3.0
```

4. VisIt can now be used similar to local installs. 

# Visualizing with ParaView

1. Type module avail paraview to see the available options. You can specify a particular version in the module command, e.g., module load paraview/5.11.0.
Note that your desktop installation of ParaView should match the version you are running on the LC cluster!
If you aren't sure what version you are using, you can open the Help > About menu item within the ParaView application. On the cluster, you can run pvserver -V to retrieve the version information.

2.  Allocate Resources, e.g., to request two nodes for 60 min:

```bash
salloc -N 2 -t 60
```

3.  Start Server(s) and Create SSH Tunnel. Specify the number of pvserver tasks, e.g., to request 16 tasks:

```bash
pvserver_parallel 16
```
You will need an SSH tunnel FROM your desktop TO this cluster.
To create a tunnel, run one of the following ON YOUR DESKTOP machine:

For Mac/Linux: 

```bash
ssh -L 11111:quartz####:11111 user@quartz.llnl.gov
```

For Windows with Plink (PuTTY Link): 

```bash
plink -L 11111:quartz####:11111 user@quartz.llnl.gov
```

4.  Connect Desktop ParaView Client
Once you have one or more pvserver tasks running on the cluster, you can connect from your desktop client. Open ParaView on your desktop (if you haven't had it running already). Then, click on the Connect icon, or select File > Connect from the menus. Here you can set up a new server configuration.

5. Enter the values as shown here to configure the connection and save it.

```bash
Server Type:  Client / Server
       Host:  localhost
       Port:  11111
```

