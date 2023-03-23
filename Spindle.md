Spindle is program designed to improve the performance of dynamic linking of HPC applications.  While small runs may not see much a benefit from using Spindle, it never degrades performance.  For running on Quartz, any run using more 43,200 processing elements(1200 nodes with 36 PE per node), Spindle should be used. 

To use Spindle place the following command, on the same line and before srun in your SLURM script;
```bash
   spindle --location=/var/tmp/USERNAME 
```
A comple line would look like;
```bash
   spindle --location=/var/tmp/USERNAME srun -n36 /usr/workspace/USERNAME/ablateOpt/ablate --input $INPUT_FILE
``` 

To read further on Spindle: https://computing.llnl.gov/projects/spindle#:~:text=Spindle%20is%20a%20tool%20for,file%20system%20into%20a%20bottleneck.