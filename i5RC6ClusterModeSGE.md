### Running InterProScan 5 in Cluster (SGE) Mode

This documentation should be read in conjunction with the information on the page [Running InterProScan 5](https://code.google.com/p/interproscan/wiki/i5RC5HowToRun).

Starting with version RC4 it is possible to run InterProScan 5 in cluster mode using Java Message Service. Currently we support  [Load Sharing Facility (LSF)](http://en.wikipedia.org/wiki/Platform_LSF) and [Sun Grid Engine](http://en.wikipedia.org/wiki/Oracle_Grid_Engine) (SGE) now known as Oracle Grid Engine. InterProScan 5 has been tested on SGE 8.1.2 running 64 bit linux.

In the cluster mode, InterProScan 5 activates a master/worker parallelisation mode which takes advantage of your cluster capabilities to distribute  the analysis components on the cluster making your job complete faster.


### Initial Setup

Before running InterProScan 5 in cluster mode, the following configuration **must** be completed correctly for your cluster setup.

Edit the `interproscan.properties` file.

Add or modify the properties below appropriately for your cluster.

Note - you **must** set the 'QUEUE\_NAME' correctly for your SGE cluster.

If you are in any doubt about any of these settings, you should consult the systems administrator who maintains your cluster.

```
#Java Virtual Machine (JVM) maximum idle time for jobs.
#Default is 180 seconds, if not specified. When reached the worker will shutdown.
jvm.maximum.idle.time.seconds=180

#JVM maximum life time for workers.
#Default is 7200 seconds, if not specified. After this period has passed the worker will shutdown unless it is busy.
jvm.maximum.life.seconds=7200

#Maximum number of jobs per clusterRunId. Default is 3000.
grid.jobs.limit=3000

#commands to start new jvms
worker.command=java -Xms1024m -Xmx1024m -jar interproscan-5.jar
worker.high.memory.command=java -Xms2048m -Xmx2048m -jar interproscan-5.jar

#SGE qsub commands
#The following 2 qsub commands are used by workers to spawn normal or high memory workers
grid.lsf.worker.command=qsub -cwd -V -b y -q QUEUE_NAME -N i5t2worker
grid.lsf.worker.high.memory.command=qsub -cwd -V -b y -q QUEUE_NAME  -N i5t2hmworker

#The following 2 qsub commands are used by the master to spawn normal or high memory workers
grid.lsf.master.command=qsub -cwd -V -b y -q QUEUE_NAME  -N i5t1worker
grid.lsf.master.high.memory.command=qsub -cwd -V -b y -q QUEUE_NAME  -N i5t1hmworker


```

### Example Usage on an SGE cluster

To enable InterProScan 5 to "farm out" analysis components on the SGE cluster, it is necessary to run the _`interproscan.sh`_ script with the `-mode cluster` switch.  This turns on the ability for the "master" to create child "worker" processes on the cluster that are able to take anlaysis steps from the master and run them remotely.

As an example:

```
./interproscan.sh -mode cluster -clusterrunid <uniqueName>  -i /path/to/sequences.fasta -b /path/to/output_file
```

**Please note**, in cases the master dies unexpectedly you might still see workers running, but they will shutdown as soon as they reach their maximum idle time.

### clusterrunid

`--clusterrunid` (alias `-crid`) is a **mandatory** option that takes an argument.


In cluster mode InterProScan 5 spawns new "worker" Java processes according to the volume of analysis that needs to be performed.
