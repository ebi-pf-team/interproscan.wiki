# Introduction

InterProScan 5 contains a robust mechanism for defining and cleaning up temporary files.  It is **essential** that this mechanism is used for **all** temporary files - do not use `/tmp/` space etc, as this will be unreliable - temporary files may not be deleted, or may be deleted before you want them to be!

This mechanism also supports a simple templating mechanism for files that allows them to be named according to the range of proteins that they concern (or, in the future, the range of member database signatures that they concern).

# Unique Directories

InterProScan 5 has been designed to allow a massive number of parallel jobs to be run at the same time.  To support this mechanism, it has an automated mechanism for creating unique directories for all work files to be stored in (and explicitly cleaned up afterwards).

Directories are created with names such as:

```
[configured working directory]/hostname_20110114_171702277_istu
```

Note that the unique directory name is created by setting the property `temporary.file.directory` to a relative or absolute path, containing the placeholder `[UNIQUE]` which is replaced by the automatically created unique directory name.  For example, the configuration `temporary.file.directory=temp/[UNIQUE]` will create a directory `temp` relative to where I5 is being run from and under this will create unique working directories for each run of I5.

The unique directory is created using a "belt and braces" approach.  The directory name comprises:

  * the name of the host that I5 is running on.
  * A timestamp down to microsecond or nanosecond precision (depending on the platform) and if necessary an integer extension on this, should there be a clash of executions of I5, starting at the same microsecond or nanosecond.

Within this directory, named directories are created for each analysis, ensuring that files required by each analysis do not name-clash. (so for example, fasta files created with the same name for different analyses will not clash).

# Defining File Name Templates

File name templates (such as the template for a fasta file) are defined in Spring configuration.  The Fasta file example illustrates this mechanism well.  In the file [core/jms-implementation/src/main/resources/spring/jobs/all-jobs-context.xml](http://code.google.com/p/interproscan/source/browse/trunk/core/jms-implementation/src/main/resources/spring/jobs/all-jobs-context.xml) a bean **fastaFileNameTemplate** is defined:

```
    <bean id="fastaFileNameTemplate" class="java.lang.String">
        <constructor-arg value="[PROTSTART]_[PROTEND].fasta"/>
    </bean>
```

As can be seen, this is a simple String object which is reused in many different Job XML files.  The value makes use of the placeholders `[PROTSTART]` and `[PROTEND]` to allow the database keys of the lowest and highest proteins to be set in the filename.

It is also possible to set `[MODSTART]` and `[MODEND]` to indicate the lower and upper boundaries of Signature database models with which the file is concerned, however there are currently no examples of this usage in the I5 source code.

This String beans are used as properties of `Step` implementations, as exemplified below.

# Working with File Name Templates in Step implementations

A simple example of a `Step` implementation that makes use of the file name templating mechanism is the [uk.ac.ebi.interpro.scan.management.model.implementations.WriteFastaFileStep](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/WriteFastaFileStep.java) implementation.

In the Pfam A analysis example, this `Step` implementation is configured as follows:

```
    <bean id="stepPfamAWriteFastaFile"           class="uk.ac.ebi.interpro.scan.management.model.implementations.WriteFastaFileStep"
          parent="abstractPfamAStep">
        <!-- This step has no dependencies, so will be scheduled first for its associated job. -->
        <property name="stepDescription" value="Create fasta file."/>
        <property name="fastaFileNameTemplate" ref="fastaFileNameTemplate"/>
        <property name="proteinDAO" ref="proteinDAO"/>
    </bean>
```

As can be seen, this passes in a reference to the `fastaFileNameTemplate` String bean to the `WriteFastaFileStep`.  This file name template is then used in the implementation of the `execute()` method:

```
    public void execute(StepInstance stepInstance, String temporaryFileDirectory) {
        String fastaFilePathName = stepInstance.buildFullyQualifiedFilePath(temporaryFileDirectory, fastaFilePathTemplate);
        List<Protein> proteins = proteinDAO.getProteinsBetweenIds(stepInstance.getBottomProtein(), stepInstance.getTopProtein());
        try {
            fastaFile.writeFastaFile(proteins, fastaFilePathName);
        } catch (IOException e) {
            throw new IllegalStateException("IOException thrown when attempting to write a fasta file to " + fastaFilePathName, e);
        } catch (WriteFastaFile.FastaFileWritingException e) {
            throw new IllegalStateException("WriteFastaFile.FastaFileWritingException thrown when attempting to write a fasta file to " + fastaFilePathName, e);
        }
    }
```

As can be seen in this example, the [uk.ac.ebi.interpro.scan.management.model.StepInstance](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/StepInstance.java) class provides utility methods to create the correct file name and path, based upon the specific details of the analysis run (e.g. the protein ID lower and upper bounds for the StepInstance):

`StepInstance.buildFullyQualifiedFilePath()`

This method is used to build the path for a file based upon the template, ensuring correct file naming and directory location so there are no clashes between processes.  In this case of course, it is providing the path / file name for the FASTA file that is being written.

As you might expect, the `StepInstance.buildFullyQualifiedFilePath()` takes the file name template, in this case `[PROTSTART]_[PROTEND].fasta`, prepends the fully-qualified directory (including the unique, timestamped directory, as explained above) and replaces `[PROTSTART]` and `[PROTEND]` to give a path such as `[configured working directory]/hostname_20110114_171702277_istu/PfamA/0000001000_0000002000.fasta`

# Ensure Temporary Files are Cleaned Up

Please ensure that any temporary files are deleted as soon as possible after they have been parsed or otherwise used in the pipeline.  This can easily be achieved using the existing [uk.ac.ebi.interpro.scan.management.model.implementations.DeleteFileStep](http://code.google.com/p/interproscan/source/browse/trunk/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/DeleteFileStep.java) implementation.
