The University at Buffalo Center for Computational Research [(CCR)](http://www.buffalo.edu/ccr.html) is UB's Supercomputing center. The following are useful links to get started at CCR:

* [CCR Getting Started](http://www.buffalo.edu/ccr/support/getting-started.html)
* [CCR Knowledge Base](https://ubccr.freshdesk.com/support/home)
* [CCR OnDemand](https://ondemand.ccr.buffalo.edu) - an integrated, single access point for all of your HPC resources
* [CCR Coldfront](https://coldfront.ccr.buffalo.edu) - resource allocation management tool built

The directions assume you are using the [new software/module environment](https://docs.ccr.buffalo.edu/en/latest/software/modules/).

## Build the latest compatible version of PETSc.
CCR uses EasyBuild for building software.  ABLATE publishes an ABLATE specific EasyBuild recipe whenever updated.

1. ssh onto CCR and request a compile node
  ```bash 
  ssh USERNAME@vortex.ccr.buffalo.edu
  ssh compile
  ```

2. Download the easy build file specific to CCR and the toolchain from (ablte.dev/content/installation/ConfigFile.html) to CCR.  

3. Build PETSc using the EasyBuild file.  This may take some time.
  ```bash
  module load easybuild
  # Update the PETSC easy build file name with the latest
  eb PETSC-xxx-yyy.eb --ignore-checksums -f
  ```

## Building ABLATE from source.  This method can be used to build ABLATE from custom source files.
1. Load the PETSc Module
  ```bash
  # Load the correct toolchain, foss/2021b is shown as an example
  module load foss/2021b
  # Load the latest petsc
  module load petsc 
  ```