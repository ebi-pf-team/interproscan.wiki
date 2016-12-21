If InterProScan is taking a long time to run, consider the following:

## Consider Chunking Large Input Files

If your input FASTA files contains a large number of sequences (especially nucleic acid sequences) then you may consider splitting your input into smaller chunks. You can then submit the smaller input files to InterProScan and process the results afterwards.

## Review Your Command Line Input Options

Do you need all the output InterProScan supplies by default? See [How to run InterProScan](HowToRun) for more details, for example you may consider options such as:
- Which result data are you interested in, do you require all applications (see -appl option)?
- Do you require the residue level annotation (see -x option)?
- Make use of the default lookup service, or your own local lookup service to avoid the need for calculating known results again (on by default).

## How to configure CPU usage? - Example cases

#### Case 1: Running InterProScan in STANDALONE mode (default)

You want to analysis sequences on a single machine using a certain amount of available cores.

Let's say your super machine has 40 cores available and you want to use all or most of the cores. How would you do that?

In your InterProScan properties file edit the following properties to:

```
#Number of embedded workers at start time
number.of.embedded.workers=1
#Maximum number of embedded workers
maxnumber.of.embedded.workers=35

#hmmer cpu options for the different jobs
hmmer3.hmmsearch.cpu.switch.pfama=--cpu 1
hmmer3.hmmsearch.cpu.switch.tigrfam=--cpu 1
hmmer3.hmmsearch.cpu.switch.gene3d=--cpu 1
hmmer3.hmmsearch.cpu.switch.superfamily=--cpu 1

hmmer2.hmmpfam.cpu.switch.smart=--cpu 1
hmmer2.hmmpfam.cpu.switch.pirsf=--cpu 1

#blastall cpu options
blastall.cpu.switch.pirsf=-a 1

#panther binary cpu options (for blastall and hmmsearch)
panther.binary.cpu.switch=-c 1
```

The **number of embedded workers** is how many you will initially start
with, while the **maxnumber** is the highest number of workers that it will
run at a time. Each embedded worker will run on one core and could start a binary, which will use a maximum of 1 core(see above e.g. HMMER3 binary). In addition the master process will run on one core.
So the best way to find out how to set the maxnumber of embedded workers is to subtract 1 core for the master process and 1 core for each embedded worker from the total number of cores available on your machine.

| **Threads** | **Cores used** |
|:------------|:---------------|
|master process|1               |
|35 embedded worker (35x1)|35              |
| **total # of cores** | **36**         |

So if there are 40 cores on your machine then you should set this number to 35. You could also change the number of CPUs used by the binaries, which will have an impact on how many embedded workers you could maximum have.

For example, if you set the cpu usage for all binaries to 4, then you would be able to set the maximum number of embedded workers 9 (1 master core + (9 * 4) embedded worker cores = 36 cores total). This would allow less binary jobs to run simultaneously, but each would run faster than if they were using 1 cpu each.

#### Case 2: Running InterProScan in CLUSTER mode

You want to analysis sequences on a cluster/farm and you would like to set the number of reserved cores for each node.

See https://github.com/ebi-pf-team/interproscan/wiki/ClusterMode
