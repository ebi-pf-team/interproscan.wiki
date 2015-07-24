# Introduction

_Credits_: The workflow / pipeline mechanism in I5 borrows some concepts and terminology from [Spring Batch](http://static.springsource.org/spring-batch/), however it is **not** implemented using Spring Batch which was found to be inappropriate for this use case.

The main actors in this process are illustrated in this diagram:

![http://interproscan.googlecode.com/svn/trunk/core/jms-implementation/documentation/jobs_steps.png](http://interproscan.googlecode.com/svn/trunk/core/jms-implementation/documentation/jobs_steps.png)

  * [Jobs](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/Jobs.java) – the full set of workflows defined by the system
  * [Job](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/Job.java) – a single workflow (e.g. an analysis)
  * [Step](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/Step.java) – e.g. defines **how** to “run HMMER3”  (concrete StepInstances implement an execute() method)
  * [StepInstance](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/StepInstance.java) – e.g. “Run HMMER3 for proteins 101 – 200”.  Describes the intent to run a Step for a particular set of proteins or models.
  * [StepExecution](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/StepExecution.java) – e.g. “First attempt to run HMMER3 for proteins 101 – 200”.  Describes an attempt at running a StepInstance.
  * **Dependencies**: Defined at the Step level.  As StepInstances are created, these dependencies cascade down to the StepInstance level as illustrated:
    * **Step dependency**: “Pfam run HMMER3” depends upon “write fasta file”
    * **StepInstance dependency**: “Pfam run HMMER3 for proteins 101 – 200” depends upon “write fasta file for proteins 101 – 200”.


### An example workflow

The following diagram illustrates how the dependencies between Steps work.

![http://interproscan.googlecode.com/svn/trunk/core/jms-implementation/documentation/example_step_dependencies.png](http://interproscan.googlecode.com/svn/trunk/core/jms-implementation/documentation/example_step_dependencies.png)
