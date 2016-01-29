If InterProScan is taking a long time to run, consider the following:

## Beware of Large Input Files

If your input FASTA files contains a large number of inputs (especially if you are analysing nucleic acid sequences) then you may wish to consider splitting your input into smaller chunks. You can then submit the individual chunks to InterProScan and collate the results.

## How to configure CPU usage? - Example cases

#### Case 1: Running InterProScan in STANDALONE mode

You want to analysis sequences on a single machine using a certain amount of available cores.

Let's say your super machine has 40 cores available and you want to use all of them. How would you do that?

In your InterProScan properties file edit the following properties to:

```
#Number of embedded workers at start time
number.of.embedded.workers=1
#Maximum number of embedded workers
maxnumber.of.embedded.workers=9

#hmmer cpu options for the different jobs
hmmer3.hmmsearch.cpu.switch.pfama=--cpu 4
hmmer3.hmmsearch.cpu.switch.tigrfam=--cpu 4
hmmer3.hmmsearch.cpu.switch.gene3d=--cpu 4
hmmer3.hmmsearch.cpu.switch.superfamily=--cpu 4

hmmer2.hmmpfam.cpu.switch.smart=--cpu 3
hmmer2.hmmpfam.cpu.switch.pirsf=--cpu 4

#blastall cpu options
blastall.cpu.switch.pirsf=-a 4

#panther binary cpu options (for blastall and hmmsearch)
panther.binary.cpu.switch=-c 4
```

The **number of embedded workers** is how many you will initially start
with, while the **maxnumber** is the highest number of workers that it will
run at a time. Each embedded worker will run on one core and could start a binary, which will use a maximum of 4 cores in worst case (see above e.g. HMMER3 binary). In addition the master process will run on one core and 2 cores are reserved for garbage collection (default setting, you can change the setting for garbage collection in your interproscan.sh file).
So the best way to find out how to set the maxnumber of embedded workers is to subtract 1 core for the master process, 2 cores for garbage collection and 4 cores for each embedded worker from the total number of cores available on your machine.

| **Threads** | **Cores used** |
|:------------|:---------------|
|master process|1               |
|Java garbage collection|2               |
|9 embedded worker (9x4)|36              |
| **total # of cores** | **39**         |

So if there are 40 cores on your machine then you should set this number to 9. You could also change the number of CPUs used by the binaries, which will have an impact on how many embedded workers you could maximum have.

For example, if you set the cpu usage for all binaries to 1, then you would be able to set the maximum number of embedded workers to 37 (1 master core + 2 garbage collection cores + 37 embedded worker cores = 40 cores total). This would allow many more binary jobs to run simultaneously, but each would run slower than if they were using 4 cpus.

#### Case 2: Running InterProScan in CLUSTER mode

You want to analysis sequences on a cluster/farm and you would like to set the number of reserved cores for each node.