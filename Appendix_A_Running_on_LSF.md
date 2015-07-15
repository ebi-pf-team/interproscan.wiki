### Running InterProScan 5 on LSF

This page should be read in conjunction with the general page on [How to Run InterProScan 5](RC4HowToRun.md).

Since this version you can run InterProScan 5 on [Load Sharing Facility](http://en.wikipedia.org/wiki/Platform_LSF) (LSF).

InterProScan 5RC4 has been tested on Platform LSF 8.0.1.

To force InterProScan 5 to use the cluster and distribute the analysis, it is necessary to set the **mode** to **distributed\_master**.  If this is not set, the analysis will be performed entirely on the single host that is running the job.  An example command line to take advantage of LSF's clustering capabilities:

```
./interproscan.sh -mode distributed_master  -clusterrunid <uniqueName>  -i /path/to/sequences.fasta -b /path/to/output_file
```

In InterProScan 5 **-clusterrunid**  or **-crid** option  is used in the LSF **bsub** command as the project option **-P**, which can be used for monitoring your distributed jobs within a single run.

In cluster mode, InterProScan 5 spawns new "worker" Java Virtual Machines (JVMs) on the cluster.  Workers are created according to the workload for the job.

You can modify default settings including the JVM idle time or the JVM memory requirement by editing the appropriate properties in the `interpro.properties` file.

```
#jvm maximum idle time
jvm.maximum.idle.time.seconds=60

#jvm maximum life
jvm.maximum.life.seconds=7200

#grid jobs limit : maximum number of jobs per clusterRunId
grid.jobs.limit=3000

#commands to start new jvms
worker.command=java -Xms32m -Xmx2048m -jar interproscan-5.jar
worker.high.memory.command=java -Xms32m -Xmx2048m -jar interproscan-5.jar

#lsf commands stubs
grid.lsf.worker.command=bsub -q QUEUE_NAME -o worker.t2.lsf.out -e worker.t2.lsf.err -J i5t2worker
grid.lsf.worker.high.memory.command=bsub -q QUEUE_NAME -o worker.t2.highmem.lsf.out -e worker.t2.highmem.lsf.err -J i5t2hmworker
grid.lsf.master.command=bsub -q QUEUE_NAME -o worker.t1.lsf.out -e worker.t1.lsf.err -J i5t1worker
grid.lsf.master.high.memory.command=bsub -q QUEUE_NAME -o worker.t1.highmem.lsf.out -e worker.t1.highmem.lsf.err -J i5t1hmworker

```
