# Running Simulations in Parallel

The ability to run a single Monte Carlo simulation across multiple CPUs can be invoked using the "cpucount" command line option.  The usage to specify using 8 CPUs is:
```
mc cpucount=8 infile=myinfile.txt
```
## Usage Notes
1. If there are only 4 CPUs resident on the computer, four simulations will be started and the remaining four will be started as the first four finish.
2. If the N, total photons to be launched, specified in the infile is not divisible by 8, the number of resulting photons that are run is floor(N/8)*8.  The normalization of the results will be determined by this number instead of N.
3. You can set "cpucount=all".  It uses "Environment.ProcessorCount" to determine how many CPUs are available. This should only be done on a private computer.  On a public cluster too many CPUs might be specified and it might take a long time to wait for that many to become available (see timing results below).

## Technical Information
1. To ensure that the random number generator used on the different CPUs generates streams that are uncorrelated, we employ the Dynamic Creator Mersenne Twister (https://github.com/MersenneTwister-Lab/dcmt).  This Dynamic Creator Mersenne Twister (dcmt) finds sub-streams within the original Mersenne Twister (MT) that do not overlap and are long enough to encompass all random numbers needed in a simulation.
2. The dcmt code was written in C and we ported it to C#.  The details of the code can be seen by cloning a copy of our source code.  Comments were added that describe the code when known.
3. We ran timing studies on the University of California, Irvine High Performance Cluster (https://rcic.uci.edu/hpc3/hpc3.html) using MCCL version 9 on 261201.  The sample infile=infile_one_layer_ROfRho_FluenceOfRhoAndZ.txt was used in all of the simulations.  The number of photons launched N was set to 1e7 and cpucount was set to 1, 2, 4, 8 and 16 (32 was tried however it took a long time before 32 were available).  We obtained the following timing results in seconds:

| N | cpucount=1 | cpucount=2 | cpucount=4 | cpucount=8 | cpucount=16
---:|       ---: |       ---: |       ---: |       ---: | ---: |
| 1e7 | 11850  | 9084  | 7871 | 6547 | 5171 |
4. One of our users found two commands that have improved the performance of parallel processing. They have to do with how the garbage collection is performed.  By entering them in your current terminal, they set environment variables prior to the MCCL run:
  
    a. set DOTNET_gcServer='1': This switches from the default workstation GC to server GC.  Using Workstation GC, all threads share one heap, and a single thread does each collection while the other 8 simulation threads wait. Using Server GC, each logical core gets its own heap and its own GC thread, so collections run in parallel and finish much faster. Trade-off: it uses more memory. 

    b. set DOTNET_GCgen0size='0x10000000': This sets how much gen0, the area which holds objects to be cleaned by the garbage collector, can hold before a collection is triggered. 0x10000000 is hexadecimal for 256 MB. A bigger gen0 therefore means fewer collections that each cost about the same. Trade-off: under server GC this budget is roughly per heap, so memory use grows. If memory gets tight, try a smaller value such as 0x4000000 (64 MB).

    We thank NeuroNickRoss for this analysis! He found performance gains by a factor of ~2.7 on a Lenovo Legion 7 with 11th Gen Intel(R) Core(TM) i7-11800H 2.30 GHz and 32 GB RAM running Windows. For more details see: https://github.com/VirtualPhotonics/Vts.MonteCarlo/discussions/39.  Upon using these commands in our analysis in Item 3 above, we found that they did not improve the performance using the HPC possibly because of multi-process and memory bandwidth contentions, and CPU cache behavior.