This is a document that describes on the run the 1St Milestone example on CCR.  This input has been tested with ABLATE v0.5.4.  Download and place the input file (input.yaml) in your scratch directory.  When run, ABLATE will download the required input files (EOS, mesh).

```yaml
---
environment:
  title: _3dSlabBurner
  tagDirectory: false
arguments: 
  automaticTimeStepCalculator: off
  petsclimiter_type: none
timestepper:
  name: theMainTimeStepper
  arguments:
    ts_type: rk
    ts_max_time: 1
    ts_max_steps: 1000000
    ts_dt: 1.0e-06
    ts_adapt_monitor: ""
flow: !ablate::flow::ReactingCompressibleFlow
  name: flowField
  mesh: !ablate::mesh::FileMesh
    name: slabBurner
    path: ../geom/slabMotor.3D.msh
    options:
      dm_refine: 3
  options:
    eulerpetscfv_type: upwind
    densityYipetscfv_type: upwind
    Tpetscfv_type: leastsquares
    velpetscfv_type: leastsquares
    yipetscfv_type: leastsquares
  parameters:
    cfl: 0.5
  eos: !ablate::eos::TChem  &eos 
    mechFile: ../mechanisms/grimech30.mech.dat
    thermoFile: ../mechanisms/grimech30.thermo.dat
  transport: !ablate::eos::transport::Sutherland
    eos: *eos
  fluxCalculator: !ablate::flow::fluxCalculator::AusmpUp
    mInf: .3 
  initialization:
    - !ablate::flow::fieldFunctions::Euler
      &eulerFlowFieldState
      state: &flowFieldState
        eos: *eos
        temperature: 
          !ablate::mathFunctions::LinearTable
          file: initConditionsEquilibrium.csv
          independent: "s"
          dependent: ["T"]
          mappingFunction: &mappingFunction  "sqrt((x-.01)^2 + (y-.01)^2 + (z-.00)^2) > 0.0085 ? 0.0 : 0.0" 
        pressure: 101325
        velocity: "0.0, 0.0, 0.0"
        massFractions:
          fieldName: massFractions
          field:
            !ablate::mathFunctions::LinearTable
            file: initConditionsEquilibrium.csv
            independent: "s"
            dependent: ['H2', 'H', 'O', 'O2', 'OH', 'H2O', 'HO2', 'H2O2', 'C', 'CH', 'CH2', 'CH2(S)', 'CH3', 'CH4', 'CO', 'CO2', 'HCO', 'CH2O', 'CH2OH', 'CH3O', 'CH3OH', 'C2H', 'C2H2', 'C2H3', 'C2H4', 'C2H5', 'C2H6', 'HCCO', 'CH2CO', 'HCCOH', 'N', 'NH', 'NH2', 'NH3', 'NNH', 'NO', 'NO2', 'N2O', 'HNO', 'CN', 'HCN', 'H2CN', 'HCNN', 'HCNO', 'HOCN', 'HNCO', 'NCO', 'N2', 'AR', 'C3H7', 'C3H8', 'CH2CHO', 'CH3CHO']
            mappingFunction: *mappingFunction 
    - !ablate::flow::fieldFunctions::DensityMassFractions
      &densityYiFlowFieldState
      state: *flowFieldState       
  boundaryConditions:
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "euler walls"
     labelIds: [29, 30]
     boundaryValue: !ablate::flow::fieldFunctions::Euler
      state:
        &wallFlowFieldState
        eos: *eos
        temperature: 300.0
        pressure: 101325
        velocity: "0.0, 0.0, 0.0"
        massFractions: !ablate::flow::fieldFunctions::MassFractions
          eos: *eos
          values: 
            - fieldName: N2
              field: 0.769306931
            - fieldName: O2
              field: 0.230693069
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "densityYi walls"
     labelIds: [29, 30]
     boundaryValue: !ablate::flow::fieldFunctions::DensityMassFractions
       state: *wallFlowFieldState  
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "euler inlet"
     labelIds: [26]
     boundaryValue: !ablate::flow::fieldFunctions::Euler
       state: &inletFieldState
         eos: *eos
         temperature: 300.0
         pressure: 101325
         velocity: "5.0, 0.0, 0.0"
         massFractions: !ablate::flow::fieldFunctions::MassFractions
           eos: *eos
           values: 
             - fieldName: N2
               field: 0.769306931
             - fieldName: O2
               field: 0.230693069
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "densityYi inlet"
     labelIds: [26]
     boundaryValue: !ablate::flow::fieldFunctions::DensityMassFractions
       state: *inletFieldState
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "euler outlet"
     labelIds: [27]
     boundaryValue: !ablate::flow::fieldFunctions::Euler
       state: &outletFieldState
         eos: *eos
         temperature: 300.0
         pressure: 101325
         velocity: "5.1508, 0.0, 0.0"
         massFractions: !ablate::flow::fieldFunctions::MassFractions
           eos: *eos
           values: 
             - fieldName: N2
               field: 0.769306931
             - fieldName: O2
               field: 0.230693069
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "densityYi outlet"
     labelIds: [27]
     boundaryValue: !ablate::flow::fieldFunctions::DensityMassFractions
       state: *outletFieldState
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "slab blowing euler"
     labelIds: [28]
     boundaryValue: !ablate::flow::fieldFunctions::Euler
       state: &slabBlowingState
         eos: *eos
         temperature: 1500.0
         pressure: 101325
         velocity: "-5.0, 5.0, 0.0"
         massFractions: !ablate::flow::fieldFunctions::MassFractions
           eos: *eos
           values: 
             - fieldName: CH4
               field: 1.0
   - !ablate::flow::boundaryConditions::EssentialGhost
     boundaryName: "slab blowing  outlet"
     labelIds: [28]
     boundaryValue: !ablate::flow::fieldFunctions::DensityMassFractions
       state: *slabBlowingState
 
  monitors:
    - !ablate::monitors::TimeStepMonitor
    - !ablate::monitors::Hdf5Monitor
      interval: 100
```

The following is an example script illustrating how to call ABLATE and pass in the input file.  An example of overwriting inputs is shown where full details are on [ablate.dev](https://ablate.dev/content/parser/RunningSimulations.html#running-ablate-from-the-command-line).

```bash
#!/bin/sh
#SBATCH --partition=general-compute --qos=general-compute
#SBATCH --time=72:00:00
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=2
#SBATCH --mem=64000
#SBATCH --job-name="ablate"
#SBATCH --mail-user=YOUREMAIL@buffalo.edu
#SBATCH --mail-type=END

# Print the current environment
echo "SLURM_JOBID="$SLURM_JOBID
echo "SLURM_JOB_NODELIST"=$SLURM_JOB_NODELIST
echo "SLURM_NNODES"=$SLURM_NNODES
echo "SLURMTMPDIR="$SLURMTMPDIR

echo "working directory = "$SLURM_SUBMIT_DIR

# Load the required modules
module load ablate/release

# The initial srun will trigger the SLURM prologue on the compute nodes.
NPROCS=`srun --nodes=${SLURM_NNODES} bash -c 'hostname' |wc -l`
echo NPROCS=$NPROCS

# The PMI library is necessary for srun
export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so

# Tell the tests what mpi command to use
export TEST_MPI_COMMAND=srun

# change to your build directory
echo "current directory ="$PWD

# Run ablate with the input file
srun -n $SLURM_NPROCS  ablate --input input.yaml  -yaml::environment::title ablate_$SLURM_JOBID -yaml::flow::mesh::options::dm_refine 4

```