## Lustre File System
Lustre is a high performance parallel distributed file system, developed under the Accelerated Strategic Computing Initiative and funded by the Department of Energy.  It is one of the most common parallel distributed file systems used by HPC clusters in the TOP500.  

At LLNL there are two main Lustre file systems:
```bash
   cd /p/lustre1/USERNAME
```
Can be used to access the older Lustre file system and
```bash
   cd /p/lustre2/USERNAME
```
Can be used to access the new optimized Lustre file system.

While Lustre has many good properties, like any tool it is important to understand how to best use it.  The following are a few quick tips;
1.  Never build executable files or libraries on a Lustre file system.
2.  Avoid accessing multiple small files on Lustre file system, i.e. keep your input files on /usr/workspace/USERNAME for Quartz.
3.  Limit the number of processes that write to the file system at any given time.

For a more detailed list of best practices and further explanations visit https://www.nas.nasa.gov/hecc/support/kb/lustre-best-practices_226.html