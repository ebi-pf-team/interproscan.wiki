

# Introduction

InterProScan 5 provides a general solution for running analysis pipelines across sets of protein sequences.  The different member databases in the InterPro Consortium use a variety of different algorithms and post processing steps to complete their analyses, each of which requires specific implementation.  This document describes the steps that a developer should follow to implement a new analysis.

Please refer to the separate WIKI page [Creating and Deleting Temporary Files](CreatingDeletingTemporaryFiles) for more details on handling files in your implementation.

# Loading Signatures / Models

For each member database, the Signatures provided must be loaded into the InterProScan database.  This usually requires parsing of at least one model file, often in the form of a plain text file or similar.  In some cases, you may find that the code already exists to meet your requirements (e.g. classes are available in the InterProScan source to load HMMER3 signatures).

In general, the code to parse the member database signatures should be located in the **IO** module.

If a suitable parser does not already exist, **implement** a [uk.ac.ebi.interpro.scan.io.ModelFileParser](https://github.com/ebi-pf-team/interproscan/tree/master/core/io/src/main/java/uk/ac/ebi/interpro/scan/io/ModelFileParser.java).  There is an abstract implementation of `ModelFileParser` that you may find convenient to extend instead: [uk.ac.ebi.interpro.scan.io.AbstractModelFileParser](https://github.com/ebi-pf-team/interproscan/tree/master/core/io/src/main/java/uk/ac/ebi/interpro/scan/io/AbstractModelFileParser.java).

Example implementations to get an idea of what the parser should be doing include:
  * [uk.ac.ebi.interpro.scan.io.gene3d.Model2SfReader](https://github.com/ebi-pf-team/interproscan/tree/master/core/io/src/main/java/uk/ac/ebi/interpro/scan/io/gene3d/Model2SfReader.java)
  * [uk.ac.ebi.interpro.scan.io.model.HmmerModelParser](https://github.com/ebi-pf-team/interproscan/tree/master/core/io/src/main/java/uk/ac/ebi/interpro/scan/io/model/HmmerModelParser.java)

Once you have implemented your `ModelFileParser` and all your junit tests are working nicely ;-), you should update the Spring configuration file in the **jms-implementation** module [core/jms-implementation/src/main/resources/spring/installer/installer-context.xml](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/src/main/resources/spring/installer/installer-context.xml).  You will need to add a bean definition for your new `ModelFileParser` and add it to the list of parsers in the `installer` bean definition near the top of the file.

# Creating and Committing Dependencies for the Member Database

The repository cannot handle very large files.  Member database model files tend to be very large indeed, perhaps 100 MB or even a couple of GB.  It is desirable therefore to create cut-down "test" versions of these files.

The standard build of InterProScan 5 includes test FASTA files.  At the time of writing, the [test file](https://github.com/ebi-pf-team/interproscan/blob/master/core/jms-implementation/support-mini-x86-32/test_proteins.fasta) contains three sequences that have been selected as being exemplary - between them they have hits in most / all of the supported member databases.

Visit http://www.ebi.ac.uk/interpo and search for these proteins.  Find out if they hit the version of the member database you are implementing - if not, you may need to add a new protein to the fasta file.  Please try to select one that has a broad range of coverage - it should have lots of InterPro member database hits.

Once you have a protein and corresponding signature accessions for the member database you are implementing, examine the model file(s) and associated resources to discover how they can be reduced to include only the signatures that will hit the representative protein.

Create a suitable directory tree (`member_database_name/version_number`) under [/jms-implementation/support-mini-x86-32/data/](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/support-mini-x86-32/bin) for your member database implementation.

This directory should be used for the model files and other resources required for testing the implementation.  Maximum file sizes should be a few tens of KB.

If you also need to add a new binary or binaries to run the analysis, these should be placed in [/jms-implementation/support-mini-x86-32/bin/](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/support-mini-x86-32/bin)

# Creating a Job XML File and Implementing the Steps

Once you can load the Signatures / models for the new member database, a good place to start is with the creation of a new job XML configuration file.  This will help you to understand the structure of the analysis you are implementing and will also guide you to work out what you need to implement.

All analyses in InterProScan 5 are defined using a Spring XML configuration file, designated as a "Job XML" file.  These files are located in the **jms-implementation** module, in the [core/jms-implementation/src/main/resources/spring/jobs/](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/src/main/resources/spring/jobs) directory.

An easy way to start is to copy one of these files as a template to base your new analysis on.

**Note** that once your "Job XML" file is complete, it needs to be imported and referenced in the [core/jms-implementation/src/main/resources/spring/jobs/all-jobs-context.xml](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/src/main/resources/spring/jobs/all-jobs-context.xml) file. (The import should be added at the top, with a reference added in the "jobs" bean).

## Example Job XML File: Pfam A Analysis

The following XML code snippets are taken from [core/jms-implementation/src/main/resources/spring/jobs/jobPfamA-context.xml](https://github.com/ebi-pf-team/interproscan/blob/master/core/jms-implementation/src/main/resources/spring/jobs/jobPfam-context.xml)

### Job Bean
Every Job XML file has one bean that configures a [uk.ac.ebi.interpro.scan.management.model.Job](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/Job.java) object:

```
    <bean id="jobPfamA" class="uk.ac.ebi.interpro.scan.management.model.Job">
        <property name="description"
                  value="A large collection of protein families, each represented by multiple sequence alignments and hidden Markov models (HMMs)"/>
        <property name="analysis" value="true"/>
    </bean>
```

  * The bean id for the job must be unique - the convention is to call it "jobAnalysisName" as in the example above.
  * Analyses **must** have the `analysis` property set to `true`.  This ensures that new step instances are created for this job, as new proteins are loaded into InterProScan.  (There are other types of job defined in InterProScan that are not analyses.)

### Steps - Typical Workflow

The majority of analyses will follow a sequence similar to this:

  1. Write out a FASTA file for the proteins to be analysed
  1. Run the analysis binary or perl script against the FASTA file to produce raw matches
  1. Delete the FASTA file
  1. Load the raw matches into the InterProScan database.
  1. Delete the raw match file
  1. Perform optional post processing and store filtered matches in the InterProScan database

Some of these steps are illustrated below, together with a description of the implementation in Java that may need to be developed, or may already exist.

### Steps - Defining Common Configuration

An InterProScan "Job" is defined as a series of inter-dependent "Steps".

It is recommended (but not essential) to define an _abstract_ "Step" bean that all of common configuration for steps in your analysis can share:

```
    <bean id="abstractPfamAStep" abstract="true" class="uk.ac.ebi.interpro.scan.management.model.Step">
        <property name="job" ref="jobPfamA"/>
        <property name="maxProteins" value="5000"/>
        <property name="createStepInstancesForNewProteins" value="true"/>
        <property name="retries" value="0"/>
        <property name="nfsDelayMilliseconds" value="${nfs.delay.milliseconds}"/>
    </bean>
```

  * It is essential that all of the steps reference the job bean of which they are a part - this is the `job` property above.
  * It is highly desirable (in terms of keeping your code straight-forward) that all of the steps in your job deal with the same maximum number of proteins - the `maxProteins` property above.
  * If you wish new `StepInstance`s to be created for this step when new proteins are loaded into the database, the `createStepInstancesForNewProteins` property must be set to `true`. Again, this is almost certainly true of all the steps in the analysis, and so can be factored out into this abstract bean definition.

### Step Implementation: The `Step` class

In the **management** module, all Steps are defined by developing a class that extends the abstract [uk.ac.ebi.interpro.scan.management.model.Step](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/Step.java) class.

Concrete extensions to `Step` must provide an implementation of the `public abstract void execute(StepInstance stepInstance, String temporaryFileDirectory);` method, in which the work to be performed by the `Step` is defined.

`Step.execute` implementations can perform pretty much any activity, similar to implementations of the `java.lang.Runnable.run()` method.  A few convenience methods are provided that are described further in the examples below.

If you examine the  [Step](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/Step.java) abstract class further, you will see that it also provides methods to set dependencies of the `Step` (other `Step`s that must be completed first), to set a description, to set a reference to the Job instance of which the `Step` is a part (mandatory) and more.  All of these parameters are set using the Spring configuration.

Implementations of `Step` can provide any additional parameters that they require, which can be injected in the Spring Job XML configuration.

### Example Step Implementation: WriteFastaFileStep

For pretty much any analysis implementation, the first `Step` you are likely to configure is the [uk.ac.ebi.interpro.scan.management.model.implementations.WriteFastaFileStep](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/WriteFastaFileStep.java)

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

As can be seen above, this is the first `Step` to be run for the analysis and so is not dependent on the completion of any other `Step`s.  The Step defines the `abstractPfamAStep` bean as its parent, inheriting the configuration defined in that bean.  In addition it defines a `stepDescription` and two additional properties that are implemented in the `WriteFastaFileStep` class.

The `WriteFastaFileStep.execute` implementation (plus a couple of fields upon which it depends):

```
    // Instantiated directly in this case, but should really be injected.
    private final WriteFastaFile fastaFile = new WriteFastaFile();
    
    // Injected by Spring
    private String fastaFilePathTemplate;

    // Injected by Spring
    private ProteinDAO proteinDAO;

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

This code snippet illustrates the use of a utility method that is available on the [uk.ac.ebi.interpro.scan.management.model.StepInstance](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/StepInstance.java) class:

`StepInstance.buildFullyQualifiedFilePath()`

This method is used to build the path for a file based upon a template, ensuring correct file naming and directory location so there are no clashes between processes.  Temporary files, such as FASTA files or binary output file locations **must** use this mechanism to resolve the directory / file name.  In this case of course, it is providing the path / file name for the FASTA file that is being written.

Also illustrated are the `StepInstance` methods `StepInstance.getBottomProtein` and `StepInstance.getTopProtein` that are called to get the range of proteins that are being processed in any particular instance of the Step.

Two other classes are used in this execution, from the **business** module, a [uk.ac.ebi.interpro.scan.business.sequence.fasta.FastaFileWriter](https://github.com/ebi-pf-team/interproscan/tree/master/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/fasta/FastaFileWriter.java) object which is responsible for writing out a FASTA file and from the **persistence** module a [uk.ac.ebi.interpro.scan.persistence.ProteinDAO](https://github.com/ebi-pf-team/interproscan/tree/master/core/persistence/src/main/java/uk/ac/ebi/interpro/scan/persistence/ProteinDAO.java) object to allow retrieval of Protein objects from the database.

### Example Step Implementation: RunHmmerBinaryStep

In common with most analyses, Pfam involves running a binary, in this case HMMER3.  Various classes have been developed to support running binaries.  As this type of Step is so common, an abstract Step [uk.ac.ebi.interpro.scan.management.model.implementations.RunBinaryStep](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/RunBinaryStep.java) for running binaries has been developed that can be extended easily for specific cases.

The `RunBinaryStep` class implements the `execute()` method, which calls an abstract method:

```
protected abstract List<String> createCommand(StepInstance stepInstance, String temporaryFileDirectory)
```

Implementations of `RunBinaryStep` implement this method to build the command.

In the Bean definition below, `RunBinaryStep` has been extended by the [uk.ac.ebi.interpro.scan.management.model.implementations.hmmer.RunHmmerBinaryStep](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/hmmer/RunHmmerBinaryStep.java).  The bean configuration for this step illustrates how this is configured.

```
    <bean id="stepPfamARunHmmer3-27.0"
          class="uk.ac.ebi.interpro.scan.management.model.implementations.hmmer.RunHmmerBinaryStep"
          parent="abstractPfamAStep-27.0">
        <property name="dependsUpon" ref="stepPfamAWriteFastaFile-27.0"/>
        <property name="stepDescription" value="Run HMMER 3 Binary for selected proteins"/>
        <property name="fullPathToBinary" value="${binary.hmmer3.hmmsearch.path}"/>
        <property name="binarySwitches" value="${hmmer3.hmmsearch.switches.pfama} ${hmmer3.hmmsearch.cpu.switch.pfama}"/>
        <property name="fullPathToHmmFile" value="${pfam-a.hmm.path.27.0}"/>
        <property name="fastaFileNameTemplate" ref="fastaFileNameTemplate"/>
        <property name="retries" value="3"/>
        <property name="usesFileOutputSwitch" value="true"/>
        <property name="outputFileNameTemplate" ref="rawAnalaysisOutputFileTemplate"/>
        <property name="requiresDatabaseAccess" value="false"/>
    </bean>
```

Note that in this example, the `fastaFileNameTemplate` is the same as that defined for the Fasta file writing step above.  In both cases, this property is set a a reference to a String object, defined as a bean with ID "`fastaFileNameTemplate`"

In addition to this, the `RunHmmerBinaryStep` class defines several additional properties.  The values injected for these properties are then assembled into the complete command (implemented as `List<String>`) by the `RunHmmerBinaryStep.createCommand()` method:

```
    @Override
    protected List<String> createCommand(StepInstance stepInstance, String temporaryFileDirectory) {
        final String fastaFilePathName = stepInstance.buildFullyQualifiedFilePath(temporaryFileDirectory, this.getFastaFileNameTemplate());
        final String outputFilePathName = stepInstance.buildFullyQualifiedFilePath(temporaryFileDirectory, this.getOutputFileNameTemplate());

        List<String> command = new ArrayList<String>();

        if (isSingleSeqMode()){
            command.add(this.getFullPathToHmmScanBinary());
        }else{
            command.add(this.getFullPathToBinary());
        }
        command.addAll(this.getBinarySwitchesAsList());
        // output file option
        if(this.isUsesFileOutputSwitch()){
            command.add("-o");
            command.add(outputFilePathName);
        }

        if(useTbloutFormat) {
            final String tblOutputFilePathName = stepInstance.buildFullyQualifiedFilePath(temporaryFileDirectory, this.getOutputFileNameTbloutTemplate());
            command.add("--tblout");
            command.add(tblOutputFilePathName);
        }

        command.add(this.getFullPathToHmmFile());
        command.add(fastaFilePathName);

        return command;
    }
```

#### What if the binary requires data to be piped in?

It is possible that the binary you are running requires data (e.g. sequence data) to be piped in.  This can be achieved by overriding the following method of `RunBinaryStep`:

```
protected InputStream createCommandInputStream(StepInstance stepInstance, String temporaryFileDirectory) throws IOException
```

This is not required for HMMER3, so is not illustrated in the example here.

### Example Step Implementation: Cleaning Up - Deleting Files

The !Pfam job cleans up after itself on two occasions - the !stepPfamADeleteFastaFile step, which delete the FASTA file following successful completion of the binary step and the !stepPfamADeleteHmmerOutput which deletes the output of the binary step, following successful parsing and persistence of the HMMER3 output.  Both of these steps use the same `Step` implementation: a [uk.ac.ebi.interpro.scan.management.model.implementations.DeleteFileStep](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/DeleteFileStep.java) instance.  The configuration for the !stepPfamADeleteFastaFile `Step` is as follows:

```
    <bean id="stepPfamADeleteFastaFile class="uk.ac.ebi.interpro.scan.management.model.implementations.DeleteFileStep" parent="abstractPfamAStep">
        <property name="dependsUpon" ref="stepPfamARunHmmer3"/>
        <property name="stepDescription" value="Delete the fasta file following successful run of HMMER3"/>
        <property name="fileNameTemplate" ref="fastaFileNameTemplate"/>
    </bean>
```

As can be seen, this is very simple to use - just provide the file name template as the value for the `fileNameTemplate` property and ensure that the `dependsUpon` property points to the step that makes final use of the file you wish to delete.

### Example Step Implementation: Parsing Raw Output

The raw output parsing step will typically involve two procedures: parsing the file to create an I5 data model representation of the raw data and storing these raw matches to the database.  The Pfam A parsing `Step` provides a typical example of this process:

```
    <bean id="stepPfamAParseHmmerOutput" class="uk.ac.ebi.interpro.scan.management.model.implementations.hmmer3.PfamA.ParsePfam_A_HMMER3OutputStep" parent="abstractPfamAStep">
        <property name="dependsUpon" ref="stepPfamARunHmmer3"/>
        <property name="stepDescription" value="Parse the output from HMMER3"/>
        <property name="hmmerOutputFileNameTemplate" ref="rawAnalaysisOutputFileTemplate"/>
        <property name="fullPathToHmmFile" value="${Pfam-A.hmm.path.24.0}"/>
        <property name="parser" ref="pfamAHmmer3SearchParser"/>
        <property name="serialGroup" value="PARSE_HMMER_3"/>
        <property name="pfamRawMatchDAO" ref="pfamRawMatchDAO"/>
        <property name="retries" value="3"/>
    </bean>
```

The two procedures in this step are managed by the two injected objects, property **parser** and property **pfamRawMatchDAO**:

#### Property 'parser'

The Parser bean is defined at the bottom of the job XML file as follows:

```
    <bean id="pfamAHmmer3SearchParser" class="uk.ac.ebi.interpro.scan.io.match.hmmer.hmmer3.Hmmer3SearchMatchParser">
        <property name="parserSupport">
            <bean class="uk.ac.ebi.interpro.scan.io.match.hmmer.hmmer3.Pfam_A_Hmmer3Hmmer3ParserSupport">
                <property name="gaValuesRetriever">
                    <bean class="uk.ac.ebi.interpro.scan.io.model.GaValuesRetriever">
                        <constructor-arg value="${Pfam-A.hmm.path.24.0}"/>
                    </bean>
                </property>
                <property name="signatureLibraryRelease" value="24.0"/>
                <property name="signatureLibrary" value="PFAM"/>
            </bean>
        </property>
    </bean>
```

As can be seen, this makes use of a class in the **io** module [uk.ac.ebi.interpro.scan.io.match.hmmer.hmmer3.Hmmer3SearchMatchParser](https://github.com/ebi-pf-team/interproscan/tree/master/core/io/src/main/java/uk/ac/ebi/interpro/scan/io/match/hmmer/hmmer3/Hmmer3SearchMatchParser.java) that is responsible for parsing the output of **hmmsearch** and returning a `Set<RawProtein<T>>` where `T extends RawMatch`.  The [uk.ac.ebi.interpro.scan.model.raw.RawProtein](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/main/java/uk/ac/ebi/interpro/scan/model/raw/RawProtein.java) class which is used to store raw matches associated with a particular protein.  Note that the `RawProtein` object is **not** persisted to the database, being a temporary data structure for convenience.

#### Property 'pfamRawMatchDAO'

In the **stepPfamAParseHmmerOutput** bean, the **pfamRawMatchDAO** property refers to the following Spring bean:

```
<bean id="pfamRawMatchDAO" class="uk.ac.ebi.interpro.scan.persistence.raw.PfamHmmer3RawMatchDAOImpl"/>
```

The [uk.ac.ebi.interpro.scan.management.model.implementations.hmmer3.PfamA.ParsePfam\_A\_HMMER3OutputStep](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/implementations/hmmer3/PfamA/ParsePfam_A_HMMER3OutputStep.java) class then takes the `Set<RawProtein<T>>` returned from the parser and passes this to the `insert()` method of the [uk.ac.ebi.interpro.scan.persistence.raw.PfamHmmer3RawMatchDAO](https://github.com/ebi-pf-team/interproscan/tree/master/core/persistence/src/main/java/uk/ac/ebi/interpro/scan/persistence/raw/PfamHmmer3RawMatchDAO.java) class.  (Note this is just the persist method of the base `RawMatchDAO` implementation).


#### Steps that must be run 'Serially'

Note that this is an example of a Step that cannot be run in a "massively parallel" mode to prevent database locking problems.  As a consequence, you will see a property **serialGroup** set to the value **PARSE\_HMMER\_3**.  This value is from an enum [uk.ac.ebi.interpro.scan.management.model.SerialGroup](https://github.com/ebi-pf-team/interproscan/tree/master/core/management/src/main/java/uk/ac/ebi/interpro/scan/management/model/SerialGroup.java).  You may add values to this enum as required.

This works by guaranteeing that any two `StepInstance`s that are in the same `SerialGroup` will **not** be run at the same time, even on a distributed I5 system.  Steps defined in different `SerialGroup`s may run at the same time.

### Example Step Implementation: Post-processing and Storing Filtered Results

The final significant step in the Pfam A analysis is the filtering of the raw matches and subsequence persistence of the filtered matches.

In general terms, post processing in I5 involves three steps:
  1. Retrieval of the raw matches for the specific member database version and set of proteins being analysed.
  1. Filtering of the raw matches - (possibly a no-op, depending on the member database).
  1. Persistence of the filtered matches to the database.

#### No-op filtering - special case

Even if the filtering step is a _no-op_, it is still necessary to perform these steps as the data model for 'filtered' results is different to the data model for 'raw' results.

**However** as an alternative, you may decide instead to persist the "filtered" result data model as part of the raw data parsing step and completely miss out the post processing step.  This will reduce the amount of data in the database, but may be less future-proof.  Be sure that there is no chance of a post-processing step being introduced if you decide to proceed in this manner!

In the Pfam A example, the `Step` bean for post processing is defined as follows:

```
    <bean id="stepPfamAPostProcessing" class="uk.ac.ebi.interpro.scan.management.model.implementations.hmmer3.PfamA.Pfam_A_PostProcessingStep" parent="abstractPfamAStep">
        <property name="dependsUpon" ref="stepPfamAParseHmmerOutput"/>
        <property name="stepDescription" value="Performs post processing on Pfam data (Hmmer 3 based)"/>
        <property name="postProcessor" ref="pfamAPostProcessor"/>
        <property name="serialGroup" value="PFAM_A_POST_PROCESSING"/>
        <property name="signatureLibraryRelease" value="24.0"/>
        <property name="signatureLibrary" value="PFAM"/>
        <property name="rawMatchDAO" ref="pfamRawMatchDAO"/>
        <property name="filteredMatchDAO" ref="pfamFilteredMatchDAO"/>
    </bean>
```

To perform the three steps outlined above, the post processing bean injects three other beans for each of the steps:

  1. Property **rawMatchDAO** to retrieve the correct raw matches.
  1. Property **postProcessor** to perform the filtering step.
  1. Property **filteredMatchDAO** to persist the filtered matches.

#### Example of FilteredMatchDAO implementation

A good example of how to start an implementation of filteredMatchDAO is to have a look at [PrintsFilteredMatchDAOImpl](https://github.com/ebi-pf-team/interproscan/tree/master/core/persistence/src/main/java/uk/ac/ebi/interpro/scan/persistence/PrintsFilteredMatchDAOImpl.java) which extends [FilteredMatchDAOImpl](https://github.com/ebi-pf-team/interproscan/tree/master/core/persistence/src/main/java/uk/ac/ebi/interpro/scan/persistence/FilteredMatchDAOImpl.java).

Furthermore you need to extend the model by a more specify implementation of abstract class **Match** (e.g. [FingerPrintsMatch](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/main/java/uk/ac/ebi/interpro/scan/model/FingerPrintsMatch.java)) and a **location entity** (e.g. [FingerPrintsLocation](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/main/java/uk/ac/ebi/interpro/scan/model/FingerPrintsMatch.java)).

# InterProScan 5 XML output

InterProScan can also give output in XML format (as well as the default TSV format). To achieve this the following code changes need to be introduced.

## Match class for the member database

Annotate the match and location classes as required, e.g. for the SuperFamily member database implementation [SuperFamilyHmmer3Match.java](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/main/java/uk/ac/ebi/interpro/scan/model/SuperFamilyHmmer3Match.java):

```
@Entity
@XmlType(name = "SuperFamilyHmmer3MatchType")
public class SuperFamilyHmmer3Match extends Match<SuperFamilyHmmer3Match.SuperFamilyHmmer3Location> {

    ...

    @XmlAttribute(required=true)
    public double getEvalue() {
        return PersistenceConversion.get(evalue);
    }

    ...

    @Entity
    @Table(name = "superfamilyhmmer3_location")
    @XmlType(name = "SuperFamilyHmmer3LocationType")
    public static class SuperFamilyHmmer3Location extends Location {
        ...
    }
}
```

## Match and Location Adapters

In the core/model/src/main/java/uk/ac/ebi/interpro/scan/model package:

1.
Add new matches type to the match adapter in [Match.java](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/main/java/uk/ac/ebi/interpro/scan/model/Match.java).

2.
Add new location type to the location adapter in [Location.java](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/main/java/uk/ac/ebi/interpro/scan/model/Location.java).

## Unit Testing

To unit test the XML Output:

1.
Add unit test class to the [core/model/src/test/java/uk/ac/ebi/interpro/scan/model](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/test/java/uk/ac/ebi/interpro/scan/model) package.

2.
Update the [SignatureLibraryReleaseTest-context.xml](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/test/resources/uk/ac/ebi/interpro/scan/model/SignatureLibraryReleaseTest-context.xml) and [ProteinMatchesHolderTest-context.xml](https://github.com/ebi-pf-team/interproscan/tree/master/core/model/src/test/resources/uk/ac/ebi/interpro/scan/model/ProteinMatchesHolderTest-context.xml) files.

# HTML and SVG output formats

Add required information about the member database to [MatchDataSource.java](https://github.com/ebi-pf-team/interproscan/tree/master/core/web/src/main/java/uk/ac/ebi/interpro/scan/web/model/MatchDataSource.java). Also choose a colour to allocate to it [database.css](https://github.com/ebi-pf-team/interproscan/tree/master/core/web/src/main/webapp/resources/css/database.css).

# Final integration steps

## Example of how to integrate new model classes to I5

1.
Add new implemented model entity classes (in general 3 lines of code) to all persistence units you find within all the different sub modules (for instance file [core/jms-implementation/src/main/resources/persistence.xml](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/src/main/resources/persistence.xml)). There are at least 8 files call persistence.xml you have to edit. At the moment there is no other way to avoid this duplication of code. Also **Note** this have to be **done before** creating new signature database!

The 3 lines should look like this:
```
  <class>uk.ac.ebi.interpro.scan.model.raw.PantherRawMatch</class>
  <class>uk.ac.ebi.interpro.scan.model.PantherMatch</class>
  <class>uk.ac.ebi.interpro.scan.model.PantherMatch$PantherLocation</class>
```

2.
Create a new H2 template database for I5 (includes testing) and commit the new version of files **interpro.h2.db** and **interpro.zip** to Subversion.
```
   A detailed explanation will follow soon.
```

## Things to do before running I5 against the new member database

1.
Add a reference of the new member database job file to [core/jms-implementation/src/main/resources/spring/jobs/all-jobs-context.xml](https://github.com/ebi-pf-team/interproscan/tree/master/core/jms-implementation/src/main/resources/spring/jobs/all-jobs-context.xml).<br>
See also "Creating a Job XML File and Implementing the Steps" above.

Additionally do not forget to import the resource of the context file (exemplary for PANTHER):<br>
<pre><code>   &lt;import resource="jobPanther-context.xml"/&gt;<br>
</code></pre>
