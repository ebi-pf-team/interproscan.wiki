## Introduction

This is likely the last "release candidate" before InterProScan 5 becomes
official.

### What is InterProScan?
[InterPro](http://www.ebi.ac.uk/interpro/) is a database which integrates together predictive information about proteins' function from a number of partner resources, giving an overview of the families that a protein belongs to and the domains and sites it contains.

Users who have novel nucleotide or protein sequences that they wish to functionally characterise can use the software package InterProScan to run the scanning algorithms from the InterPro database in an integrated way.  Sequences are submitted in FASTA format. Matches are then calculated against all of the required member database's signatures and the results are then output in a variety of formats.

### Supported Platforms

  * 32 bit Linux
  * 64 bit Linux

_There are no versions planned for_ **Windows** or **Apple (MAC OS X)** _operating systems._

This is due to constraints in the various third-party binaries that InterProScan runs.

### New in Release Candidate 7

  * Synchronized with [InterPro version 43.1](http://www.ebi.ac.uk/interpro/release_notes.html)
  * PFAM - updated to version 27.0
  * Ability to convert InterProScan 5 XML to v4.8 raw format


#### New features
  * [CONVERT mode option](InterProScan5ConvertMode.md) - Ability to convert InterProScan 5 XML into any other output format


#### Changes
  * Generic cluster mode configuration setup (allows easier setup of other clusters then the supported LSF and SGE)
  * All [output formats](InterProScan5OutputFormats.md) are now also available for nucleic acid sequences (TSV, XML, GFF3, HTML, SVG).
  * New XML schema target namespace.

### How is InterProScan 5 different to InterProScan 4?
InterProScan 5  differs from [InterProScan v4.x](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/index.html) in the following ways:

  * New analysis type: [Phobius](http://phobius.sbc.su.se/) for transmembrane and signal peptide prediction
  * New feature: ability to map InterPro results back to the original nucleotide sequences that were submitted
  * New feature: option to look up biological pathways that the protein is potentially involved in
  * New output formats: "IMPACT" XML format and GFF3.0
  * Improved graphical (HTML and SVG) representations of the protein matches

#### LSF Cluster users

Interproscan 5 allows components of the analysis to be farmed out on an LSF or SGE cluster.
Full details of this can be found in [Running in Cluster Mode](InterProScan5ClusterMode.md)

## Installation Requirements

Note that InterProScan and the individual member database analyses are  processor and memory intensive.

A minimum recommended specification is 2 cores and 4 GB of RAM, which will allow the analysis of perhaps 5 - 10 sequences at one go.

Software requirements:

  * Linux, 32 bit or 64 bit (64 bit recommended).
  * Perl (default on most Linux distributions)
  * The **Oracle / Sun** Java 6 JVM
  * Environment variables set
    * JAVA\_HOME should point to the location of the JVM
    * $JAVA\_HOME/bin should be added to the CLASSPATH

#### Which version of Linux am I running?

To determine if you have a 32 bit or a 64 bit distribution, enter on the command line:

```
uname -a
```

The exact response will depend upon the hardware vendor & architecture, however typical responses may look like:

**64 Bit** as hinted by x86\_64
```
$ uname -a
Linux bob.com 2.6.32-358.6.2.el6.x86_64 #1 SMP Tue May 14 15:48:21 EDT 2013 x86_64 x86_64 x86_64 GNU/Linux
```

**32 Bit** as hinted by i686
```
$ uname -a
Linux jim.com 2.6.32-50-generic-pae #112-Ubuntu SMP Tue Jul 9 20:44:31 UTC 2013 i686 GNU/Linux
```

If you are still in any doubt, ask your systems administrator.

#### Testing the Java Environment

To test your environment, enter on the command line

```
java -version
```

This should report a version of java is available, similar to:

```
java version "1.6.0_23"
Java(TM) SE Runtime Environment (build 1.6.0_23-b05)
Java HotSpot(TM) Server VM (build 19.0-b09, mixed mode)
```

**The version number should starts with 1.6.** The third line should include "Java HotSpot (TM)"

_InterProScan 5 will probably work with Java 1.7+.  We have not tested this yet however and cannot support installations using this version of Java._

InterProScan 5 will also work if the version information reports the OpenJDK JVM,  though we have not extensively tested on OpenJDK. If InterProScan 5 fails to run on OpenJDK, you can  obtain and install the Oracle / Sun JVM. (See http://www.oracle.com/technetwork/java/javase/downloads/index.html).

To test that Perl is installed, enter on the command line

```
perl -version
```

This should report a version of Perl is available, similar to:

```
This is perl, v5.10.1 (*) built for i486-linux-gnu-thread-multi

Copyright 1987-2009, Larry Wall

...etc
```

A default Perl installation is sufficient: no third party Perl modules need to be installed.

## Obtaining a copy of InterProScan 5

To have a complete install of the InterProScan 5 software you need to complete the following 3 steps:

  1. [Install the core InterProScan software](i5RC7HowToObtainingACopy#1._Obtaining_the_core_InterProScan_software.md)
  1. [Install Panther Models](i5RC7HowToObtainingACopy#2._Installing_Panther_Models.md)
  1. [Install/configure the  Pre-calculated Match Lookup Service](i5RC7HowToObtainingACopy#3._Using_the_Pre-calculated_Match_Lookup_Service.md)

### 1. Obtaining the core InterProScan software

The compressed distribution is approximately 3.4GB and expands to approximately 10GB.

Note that the 32 bit distribution will not work on 64 bit Linux and vice versa.

#### 32 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-32-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-32-bit.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC7-32-bit.tar.gz.md5
# Must return *interproscan-5-RC7-32-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```



(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-32-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-32-bit.tar.gz))

#### 64 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-64-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-64-bit.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC7-64-bit.tar.gz.md5
# Must return *interproscan-5-RC7-64-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-64-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/interproscan-5-RC7-64-bit.tar.gz))

As the compressed file is very large, it is **strongly recommended** that you use md5sum to check that the file has been downloaded without errors, as described above.

Extract the tar ball:

```
tar -pxvzf interproscan-5-RC7-*-bit.tar.gz

# where:
#     p = preserve the file permissions
#     x = extract files from an archive
#     v = verbosely list the files processed
#     z = filter the archive through gzip
#     f = use archive file
```

This is a completely self-contained version that includes member database specific binaries and model / signature files.  This should run 'out of the box' on a Linux system.  Note that it excludes Panther (which can be downloaded separately - see below) and analyses that contain components for which you are obliged to acquire your own license.

### 2. Installing Panther Models

InterProScan 5 includes the [Panther member database analysis](http://www.pantherdb.org/).

  * RC7 includes the **same version of Panther as RC2 onwards**, so you can avoid re-downloading if you already have this version.
  * If you are upgrading from RC1 you **must** download and install this version to include Panther analyses.

#### Before Installing Panther Data

First ensure you have extracted the appropriate 32-bit or 64-bit distribution of InterProScan 5

The path where this is extracted will be referred to below as `[InterProScan5 home]`.


#### Download the Panther model data

Download the latest Panther data files from the FTP site into the `[InterProScan5 home]/data/` directory:

```
cd [InterProScan5 home]/data/

wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/data/panther-data-7.2.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/data/panther-data-7.2.tar.gz.md5
```

This is a very large file, (approximately 4.6 GB) so it is **strongly recommended** that you check the MD5 checksum on the file after you have downloaded it:

```
md5sum -c panther-data-7.2.tar.gz.md5
# This must return *panther-data-7.2.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

#### Install Panther Data

Extract the Panther data files to the required location, e.g.

```
cd [InterProScan5 home]/data

tar -pxvzf panther-data-7.2.tar.gz
```

#### OPTIONAL: Installing Panther in a different location

You may wish to install the Panther data files in a different location on the file system.  If you do this, you will need to edit the
`[InterProScan5 home]/interproscan.properties` file and set the following
property to point to the correct location:

```
panther.models.dir.7.2=PATH_TO/panther/7.2/model
```

### 3. Using the Pre-calculated Match Lookup Service

The pre-calculated match lookup web service is able to provide matches to more than 30 million protein sequences, including all of the sequence in UniProtKB. InterProScan 5 uses this service to retrieve pre-calculated matches, reducing the need for compute on your server and speeding up the response time.

As this is a web service, your servers will need to have external access to http://www.ebi.ac.uk to use it.

If you are behind a firewall that prevents such access and you are unable to configure access, you could
  * **either** [download and install the InterProScan 5 lookup service](i5RC7LocalLookupService.md) locally
  * **or** turn off the use of this service, which means the analysis will run locally without any match lookup
> > To turn off the use of the service, either use the -dp command line option or edit **interproscan.properties** and add a # to the start of the following line to comment out the line or delete the following line, near the bottom of the file:
```
precalculated.match.lookup.service.url=http://www.ebi.ac.uk/interpro/match-lookup
```

It is important to note that the running version of the Pre-calculated match lookup service will be synchronized with the currently available version of InterProScan 5.

## Running InterProScan 5

Once you have uncompressed your download, you can run it directly from the command line.

Run the supplied shell script.  If you run this script with no arguments, you will be presented with the usage instructions:
```
./interproscan.sh
```

After a short delay, you will see the following **usage instructions**:

```
Welcome to !InterProScan v5.
usage: java -XX:+UseParallelGC -XX:+AggressiveOpts
            -XX:+UseFastAccessorMethods -Xms512M -Xmx2048M -jar
            interproscan-5.jar

Please give us your feedback by sending an email to
interhelp@ebi.ac.uk
 -appl,--applications <ANALYSES>            Optional, comma separated list
                                            of analyses.  If this option
                                            is not set, ALL analyses will
                                            be run.
 -b,--output-file-base <OUTPUT-FILE-BASE>   Optional, base output filename
                                            (relative or absolute path).
                                            Note that this option and the
                                            --outfile (-o) option are
                                            mutually exclusive.  The
                                            appropriate file extension for
                                            the output format(s) will be
                                            appended automatically. By
                                            default the input file
                                            path/name will be used.
 -dp,--disable-precalc                      Optional.  Disables use of the
                                            precalculated match lookup
                                            service.  All match
                                            calculations will be run
                                            locally.
 -f,--formats <OUTPUT-FORMATS>              Optional, case-insensitive,
                                            comma separated list of output
                                            formats. Supported formats are
                                            TSV, XML, GFF3 and HTML.
                                            Default for protein sequences
                                            are TSV, XML and GFF3, or for
                                            nucleotide sequences GFF3 and
                                            XML.
 -goterms,--goterms                         Optional, switch on look up of
                                            corresponding Gene Ontology
                                            annotation (IMPLIES -iprlookup
                                            option)
 -i,--fasta <FASTA-FILE-PATH>               Optional, path to fasta file
                                            that should be loaded on
                                            Master startup.
 -iprlookup,--iprlookup                     Switch on look up of
                                            corresponding InterPro
                                            annotation.
 -ms,--minsize <MINIMUM-SIZE>               Optional, minimum nucleotide
                                            size of ORF to report. Will
                                            only be considered if n is
                                            specified as a sequence type.
                                            Please be aware of the fact
                                            that if you specify a too
                                            short value it might be that
                                            the analysis takes a very long
                                            time!
 -o,--outfile <EXPLICIT_OUTPUT_FILENAME>    Optional explicit output file
                                            name (relative or absolute
                                            path).  Note that this option
                                            and the --output-file-base
                                            (-b) option are mutually
                                            exclusive. If this option is
                                            given, you MUST specify a
                                            single output format using the
                                            -f option.  The output file
                                            name will not be modified.
                                            Note that specifying an output
                                            file name using this option
                                            OVERWRITES ANY EXISTING FILE.
 -pa,--pathways                             Optional, switch on look up of
                                            corresponding Pathway
                                            annotation (IMPLIES -iprlookup
                                            option)
 -T,--tempdir <TEMP-DIR>                    Optional, specify temporary
                                            file directory (relative or
                                            absolute path). The default
                                            location is temp/.
 -t,--seqtype <SEQUENCE-TYPE>               Optional, the type of the
                                            input sequences (dna/rna (n)
                                            or protein (p)).  The default
                                            sequence type is protein.
 -mode                                      Optional. The default mode is
                                            standalone, which can be 
                                            changed to cluster mode.
Copyright (c) EMBL European Bioinformatics Institute, Hinxton, Cambridge,
UK. (http://www.ebi.ac.uk) The InterProScan software itself is provided
under the Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0.html). Third party components
(e.g. member database binaries and models) are subject to separate
licensing - please see the individual member database websites for
details.
Available analyses:
                 TIGRFAM-{version} : TIGRFAMs are protein families based on Hidden Markov Models or HMMs
                   PIRSF-{version} : The PIRSF concept is being used as a guiding principle to provide comprehensive and non-overlapping clustering of UniProtKB sequences into a hierarchical order to reflect their evolutionary relationships.
                ProDom-{version} : ProDom is a comprehensive set of protein domain families automatically generated from the UniProt Knowledge Database.
                  Panther-{version} : Analysis Panther-{version} is deactivated, because the resources expected at the following paths do not exist: data/panther/{version}/model
                     SMART-{version} : SMART allows the identification and analysis of domain architectures based on Hidden Markov Models or HMMs
        PrositeProfiles-{version} : PROSITE consists of documentation entries describing protein domains, families and functional sites as well as associated patterns and profiles to identify them
              HAMAP-{version} : High-quality Automated and Manual Annotation of Microbial Proteomes
                   PfamA-{version} : A large collection of protein families, each represented by multiple sequence alignments and hidden Markov models (HMMs)
        PrositePatterns-{version} : PROSITE consists of documentation entries describing protein domains, families and functional sites as well as associated patterns and profiles to identify them
                  PRINTS-{version} : A fingerprint is a group of conserved motifs used to characterise a protein family
             SuperFamily-{version} : SUPERFAMILY is a database of structural and functional annotation for all proteins and genomes.
                    Coils-{version} : Prediction of Coiled Coil Regions in Proteins
                 Gene3d-{version} : Structural assignment for whole genes and genomes using the CATH domain structure database

Deactivated analyses:
    SignalP-GRAM_POSITIVE-{version} : Analysis SignalP-GRAM_POSITIVE-{version} is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.{version}.path
    SignalP-GRAM_NEGATIVE-{version} : Analysis SignalP-GRAM_NEGATIVE-{version} is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.{version}.path
              SignalP-EUK-{version} : Analysis SignalP-EUK-{version} is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.{version}.path
                 Phobius-{version} : Analysis Phobius-{version} is deactivated, because the following parameters are not set in the interproscan.properties file: binary.phobius.pl.path.{version}
                   TMHMM-{version} : Analysis TMHMM-{version} is deactivated, because the following parameters are not set in the interproscan.properties file: binary.tmhmm.path
```

The latest analysis versions can be obtained by running the InterProScan script without any options specified.

### InterProScan 5 test run

This distribution of InterProScan 5 provides a set of protein test sequences, which you can use to check how InterProScan 5 behaves on your system. Run the following command:

```
./interproscan.sh -i test_proteins.fasta -f tsv
```

**What should you get?**

InterProScan 5 should run through properly without any warnings and it will create a TSV output file containing several member database matches, including Gene3d, PIRSF etc.


### Command-line options

#### -dp / --disable-precalc (optional)

InterProScan is a computationally expensive program, sometimes taking a couple of minutes to characterise a single sequence.  It calculates matches to InterPro signatures based purely on the amino acid sequence that is submitted to it.  Therefore, 2 identical amino acid sequences will produce identical outputs (although if the sequences differ by just one residue, the outputs may or may not be the same).  We can take advantage of this feature, and increase the speed of InterProScan, by pre-calculating matches for sequences already found in UniProtKB.  When a sequence is submitted to it, InterProScan calculates an MD5 checksum for the amino acid sequence and then uses that checksum to check the [pre-calculated lookup service](https://code.google.com/p/interproscan/wiki/PrecalculatedMatchLookup) to see whether it has already been encountered.  If it has, the pre-calculated results are returned to the user; if not, the InterProScan search algorithms are run against the sequence.

By default, InterProScan has this option turned on.  If you wish to turn it off, you should add the "--disable-precalc" option to the command line.  Users also have the option of using an EBI-hosted instance of the look-up service (this is what is enabled by default) or downloading a copy and running it locally.  For more information, read the section on [configuring the match lookup service](#Configuring_the_Pre-calculated_Match_Lookup_Service.md) below

#### -appl / --applications _application\_name_ (optional)

By default, **all** available analyses are run, however if you wish to restrict to a single analysis, use the **-appl** option.  The argument to the **-appl** option should be one of the analyses named at the bottom of the usage instructions. Analysis names may or may not contain version numbers. For example:

```
./interproscan.sh -appl PfamA -i /path/to/sequences.fasta
```

If you wish to specifically run two or more analyses you can include multiple **-appl** arguments:

```
./interproscan.sh -appl PfamA-27.0 -appl PRINTS-42.0 -i /path/to/sequences.fasta
```

or you can use a single **-appl** option with a comma-separated list of analyses:
```
./interproscan.sh -appl PfamA,PRINTS -i /path/to/sequences.fasta
```

A list of all available analyses is in the section "[Included Analyses](#Included_Analyses.md)"

#### -i / --fasta _sequence\_file_

To analyse the contents of a fasta file, you should add one argument as in the following example:

```
./interproscan.sh -i /path/to/sequences.fasta
```

This will return results in the default formats as described above, i.e., for protein sequences, return TSV, XML and GFF3 files or for nucleotide sequences, return GFF3 and XML files with file names based upon the name of the fasta file. (**sequences.tsv, sequence.xml, sequences.gff3** in this case).

#### -iprlookup,--iprlookup (optional)

Option that provides mappings from matched member database signatures to the InterPro entries that they are integrated into.

#### -goterms,--goterms (optional)

Option that provides mappings to the Gene Ontology (GO).  These mappings are based on the matched manually curated InterPro entries. (IMPLIES -iprlookup option)

#### -b / --output-file-base _file\_name_ (optional)

Optionally, you can supply a path and base name (excluding a file extension) for the results file as follows:

```
./interproscan.sh -i /path/to/sequences.fasta -b /path/to/output_file
```

**The appropriate file extension will be added to each output file**, depending upon the format(s) requested.  (It is therefore recommended that you do **not** include a file extension yourself.)

Note that using this option will **not** overwrite existing files.  If a file with the required name exists at the path specified, the provided file name will have 'underscore\_number' appended in front of the file extension.

#### -o / --outfile (optional)
This command can be given **instead** of the -b option.  If you provide this argument, you **must** specify a single output format.  The output file will be given the name specified by this option.

Note that this option **will overwrite** existing files with the same path / name.

#### -pa / --pathways (optional)

Option that provides mappings from matches to pathway information, which is based on the matched manually curated InterPro entries. (IMPLIES -iprlookup option)

#### -t / --seqtype (optional)

InterProScan 5 supports analysis of both protein and nucleic acid sequences (DNA/RNA). Your input sequences are interpreted as protein sequences by default. If you like to scan nucleotide sequences you must set the -t option:

```
./interproscan.sh -t n -i /path/to/sequences.fasta
```

#### -T / --tempdir (optional)

Optionally, you can specify the location of the InterProScan 5 temporary directory. This directory is used as a working directory. The default temporary directory will be in the same directory as the InterProScan 5 script file (interproscan.sh).  By default, this directory is completely cleaned up after InterProScan 5 finished all analyses successfully.

Example usage:

```
./interproscan.sh -T /path/to/temp-directory -i /path/to/sequences.fasta
```


---


### Included Analyses

This distribution of InterProScan includes:
  * [ProDom](http://prodom.prabi.fr/prodom/current/html/home.php)
  * [HAMAP](http://hamap.expasy.org/)
  * [PANTHER](http://www.pantherdb.org/)
  * [TIGRFAMs](http://www.jcvi.org/cgi-bin/tigrfams/index.cgi)
  * [SUPERFAMILY](http://supfam.cs.bris.ac.uk/SUPERFAMILY/)
  * [PRINTS](http://www.bioinf.manchester.ac.uk/dbbrowser/PRINTS/index.php)
  * [PIRSF](http://pir.georgetown.edu/pirwww/dbinfo/pirsf.shtml)
  * [Gene3D](http://gene3d.biochem.ucl.ac.uk/Gene3D/)
  * [COILS](http://www.ch.embnet.org/software/COILS_form.html)
  * [PROSITE](http://prosite.expasy.org/) (Profiles and Patterns)
  * [Pfam A](http://pfam.sanger.ac.uk/)
  * [SMART](http://smart.embl-heidelberg.de/) (unlicensed components only by default - this analysis has simplified post-processing that includes an E-value filter, however you should not expect it to give the same match output as the fully licensed version of SMART)

A number of other analyses are available in InterProScan 5.  These analyses use licensed code and data provided by third parties.  If you wish to run these analyses it will be necessary for you to obtain a licence from the vendor and configure your local InterProScan 5 installation to use these:
  * [Phobius](http://phobius.sbc.su.se/) (licensed software)
  * [SMART](http://smart.embl-heidelberg.de/) (licensed components)
  * [TMHMM](http://www.cbs.dtu.dk/services/TMHMM/)
  * [SignalP](http://www.cbs.dtu.dk/services/SignalP/)

The InterPro team would like to thank the developers and maintainers of all of these analyses for their valued and on-going support.


---


### Output Format

You will find the new 'Output formats' section [here](InterProScan5OutputFormats.md)


---


### Optional Configuration

#### Working directory for temporary files

There is a second way of changing temporary/working directory beyond the -T option (where fasta files, binary output etc. are written to).  You can do this by editing the **interproscan.properties** file and change the path for the property:

```
temporary.file.directory=temp/[UNIQUE]
```

**NOTE**: Leave **/[!UNIQUE]** on the end - this is replaced with a timestamped / unique directory for each run.  This directory is cleaned up and deleted at the end of each run of InterProScan 5.

#### Configuring the Pre-calculated Match Lookup Service

As this is a web service, your servers will need to have external access to http://www.ebi.ac.uk to use it.  If you are behind a firewall that prevents such access and you are unable to configure access, you can either turn off use of this service or download a copy (see the developer documentation to learn how)

To turn off use of the service, either use the -dp command line option, or edit **interproscan.properties** and comment out`*` or delete the following line, near the bottom of the file:

```
precalculated.match.lookup.service.url=http://www.ebi.ac.uk/interpro/match-lookup
```

**`*`(To comment the line out, add a # to the start of the line.)**

### Running InterProScan 5 on an LSF/SGE Cluster
Please see [InterProScan5ClusterMode](InterProScan5ClusterMode.md)

# Output Formats

In this version of InterProScan, you can retrieve output in any of the following five formats:

  * TSV: a simple tab-delimited file format
  * XML: the new "IMPACT" XML format ([XSD available here](http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5)).
  * GFF3: The [GFF 3.0](http://gmod.org/wiki/GFF#GFF3_Format) format
  * HTML: An HTML representation of the protein matches
  * SVG: An Scalable Vector Graphics representation of the protein matches

Previous versions of InterProScan 5 (I5RC1 - I5RC6) could only output data for nucleotide sequences in XML and GFF3. This has now changed and InterProScan 5 can output results for nucleotide sequences in all formats. **Please note** you can only trace protein match positions to the original nucleotide sequence with GFF3 and XML.

You can override the default output formats using the **-f** option, e.g.:

```
./interproscan.sh -f XML -f HTML -i /path/to/sequences.fasta -b /path/to/output_file
```
or
```
./interproscan.sh -f XML, HTML -i /path/to/sequences.fasta -b /path/to/output_file
```

These two equivalent commands will output the results in XML and HTML format.

## Tab-separated values format (TSV)

Basic tab delimited format.

### Example Output
```
P51587	14086411a2cdf1c4cba63020e1622579	3418	Pfam	PF09103	BRCA2, oligonucleotide/oligosaccharide-binding, domain 1	2670	2799	7.9E-43	T	15-03-2013
P51587	14086411a2cdf1c4cba63020e1622579	3418	ProSiteProfiles	PS50138	BRCA2 repeat profile.	1002	1036	0.0	T	18-03-2013	IPR002093	BRCA2 repeat	GO:0005515|GO:0006302
P51587	14086411a2cdf1c4cba63020e1622579	3418	Gene3D	G3DSA:2.40.50.140		2966	3051	3.1E-52	T	15-03-2013
...
```

The TSV format presents the match data in columns as follows:

  1. Protein Accession (<font color='339999'>e.g. P51587</font>)
  1. Sequence MD5 digest (<font color='339999'>e.g. 14086411a2cdf1c4cba63020e1622579</font>)
  1. Sequence Length (<font color='339999'>e.g. 3418</font>)
  1. Analysis (<font color='339999'>e.g. Pfam / PRINTS / Gene3D</font>)
  1. Signature Accession (<font color='339999'>e.g. PF09103 / G3DSA:2.40.50.140</font>)
  1. Signature Description (<font color='339999'>e.g. BRCA2 repeat profile</font>)
  1. Start location
  1. Stop location
  1. Score - is the e-value of the match reported by member database method (<font color='339999'>e.g. 3.1E-52</font>)
  1. Status - is the status of the match (T: true)
  1. Date - is the date of the run
  1. (InterPro annotations - accession (e.g. IPR002093) - optional column; only displayed if -iprscan option is switched on)
  1. (InterPro annotations - description (e.g. BRCA2 repeat) - optional column; only displayed if -iprscan option is switched on)
  1. (GO annotations (e.g. GO:0005515) - optional column; only displayed if --goterms option is switched on)
  1. (Pathways annotations (e.g. REACT\_71) - optional column; only displayed if --pathways option is switched on)

## Extensible Markup Language (XML)

XML representation of the matches - this is the richest form of the data. The XML Schema Definition (XSD) is available [here](http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5).

### Example Output
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<protein-matches xmlns="http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5">
    <protein>
        <sequence md5="14086411a2cdf1c4cba63020e1622579">MPIGSKERPTFFEIFKTRCNKADLGPISLNWFEELSSEAPPYNSEPAEESEHKNNNYEPNLFKTPQRKPSYNQLASTPIIFKEQGLTLPLYQSPVKELDKFKLDLGRNVPNSRHKSLRTVKTKMDQADDVSCPLLNSCLSESPVVLQCTHVTPQRDKSVVCGSLFHTPKFVKGRQTPKHISESLGAEVDPDMSWSSSLATPPTLSSTVLIVRNEEASETVFPHDTTANVKSYFSNHDESLKKNDRFIASVTDSENTNQREAASHGFGKTSGNSFKVNSCKDHIGKSMPNVLEDEVYETVVDTSEEDSFSLCFSKCRTKNLQKVRTSKTRKKIFHEANADECEKSKNQVKEKYSFVSEVEPNDTDPLDSNVAHQKPFESGSDKISKEVVPSLACEWSQLTLSGLNGAQMEKIPLLHISSCDQNISEKDLLDTENKRKKDFLTSENSLPRISSLPKSEKPLNEETVVNKRDEEQHLESHTDCILAVKQAISGTSPVASSFQGIKKSIFRIRESPKETFNASFSGHMTDPNFKKETEASESGLEIHTVCSQKEDSLCPNLIDNGSWPATTTQNSVALKNAGLISTLKKKTNKFIYAIHDETSYKGKKIPKDQKSELINCSAQFEANAFEAPLTFANADSGLLHSSVKRSCSQNDSEEPTLSLTSSFGTILRKCSRNETCSNNTVISQDLDYKEAKCNKEKLQLFITPEADSLSCLQEGQCENDPKSKKVSDIKEEVLAAACHPVQHSKVEYSDTDFQSQKSLLYDHENASTLILTPTSKDVLSNLVMISRGKESYKMSDKLKGNNYESDVELTKNIPMEKNQDVCALNENYKNVELLPPEKYMRVASPSRKVQFNQNTNLRVIQKNQEETTSISKITVNPDSEELFSDNENNFVFQVANERNNLALGNTKELHETDLTCVNEPIFKNSTMVLYGDTGDKQATQVSIKKDLVYVLAEENKNSVKQHIKMTLGQDLKSDISLNIDKIPEKNNDYMNKWAGLLGPISNHSFGGSFRTASNKEIKLSEHNIKKSKMFFKDIEEQYPTSLACVEIVNTLALDNQKKLSKPQSINTVSAHLQSSVVVSDCKNSHITPQMLFSKQDFNSNHNLTPSQKAEITELSTILEESGSQFEFTQFRKPSYILQKSTFEVPENQMTILKTTSEECRDADLHVIMNAPSIGQVDSSKQFEGTVEIKRKFAGLLKNDCNKSASGYLTDENEVGFRGFYSAHGTKLNVSTEALQKAVKLFSDIENISEETSAEVHPISLSSSKCHDSVVSMFKIENHNDKTVSEKNNKCQLILQNNIEMTTGTFVEEITENYKRNTENEDNKYTAASRNSHNLEFDGSDSSKNDTVCIHKDETDLLFTDQHNICLKLSGQFMKEGNTQIKEDLSDLTFLEVAKAQEACHGNTSNKEQLTATKTEQNIKDFETSDTFFQTASGKNISVAKESFNKIVNFFDQKPEELHNFSLNSELHSDIRKNKMDILSYEETDIVKHKILKESVPVGTGNQLVTFQGQPERDEKIKEPTLLGFHTASGKKVKIAKESLDKVKNLFDEKEQGTSEITSFSHQWAKTLKYREACKDLELACETIEITAAPKCKEMQNSLNNDKNLVSIETVVPPKLLSDNLCRQTENLKTSKSIFLKVKVHENVEKETAKSPATCYTNQSPYSVIENSALAFYTSCSRKTSVSQTSLLEAKKWLREGIFDGQPERINTADYVGNYLYENNSNSTIAENDKNHLSEKQDTYLSNSSMSNSYSYHSDEVYNDSGYLSKNKLDSGIEPVLKNVEDQKNTSFSKVISNVKDANAYPQTVNEDICVEELVTSSSPCKNKNAAIKLSISNSNNFEVGPPAFRIASGKIVCVSHETIKKVKDIFTDSFSKVIKENNENKSKICQTKIMAGCYEALDDSEDILHNSLDNDECSTHSHKVFADIQSEEILQHNQNMSGLEKVSKISPCDVSLETSDICKCSIGKLHKSVSSANTCGIFSTASGKSVQVSDASLQNARQVFSEIEDSTKQVFSKVLFKSNEHSDQLTREENTAIRTPEHLISQKGFSYNVVNSSAFSGFSTASGKQVSILESSLHKVKGVLEEFDLIRTEHSLHYSPTSRQNVSKILPRVDKRNPEHCVNSEMEKTCSKEFKLSNNLNVEGGSSENNHSIKVSPYLSQFQQDKQQLVLGTKVSLVENIHVLGKEQASPKNVKMEIGKTETFSDVPVKTNIEVCSTYSKDSENYFETEAVEIAKAFMEDDELTDSKLPSHATHSLFTCPENEEMVLSNSRIGKRRGEPLILVGEPSIKRNLLNEFDRIIENQEKSLKASKSTPDGTIKDRRLFMHHVSLEPITCVPFRTTKERQEIQNPNFTAPGQEFLSKSHLYEHLTLEKSSSNLAVSGHPFYQVSATRNEKMRHLITTGRPTKVFVPPFKTKSHFHRVEQCVRNINLEENRQKQNIDGHGSDDSKNKINDNEIHQFNKNNSNQAAAVTFTKCEEEPLDLITSLQNARDIQDMRIKKKQRQRVFPQPGSLYLAKTSTLPRISLKAAVGGQVPSACSHKQLYTYGVSKHCIKINSKNAESFQFHTEDYFGKESLWTGKGIQLADGGWLIPSNDGKAGKEEFYRALCDTPGVDPKLISRIWVYNHYRWIIWKLAAMECAFPKEFANRCLSPERVLLQLKYRYDTEIDRSRRSAIKKIMERDDTAAKTLVLCVSDIISLSANISETSSNKTSSADTQKVAIIELTDGWYAVKAQLDPPLLAVLKNGRLTVGQKIILHGAELVGSPDACTPLEAPESLMLKISANSTRPARWYTKLGFFPDPRPFPLPLSSLFSDGGNVGCVDVIIQRAYPIQWMEKTSSGLYIFRNEREEEKEAAKYVEAQQKRLEALFTKIQEEFEEHEENTTKPYLPSRALTRQQVRALQDGAELYEAVKNAADPAYLEGYFSEEQLRALNNHRQMLNDKKQAQIQLEIRKAMESAEQKEQGLSRDVTTVWKLRIVSYSKKEKDSVILSIWRPSSDLYSLLTEGKRYRIYHLATSKSKSKSERANIQLAATKKTQYQQLPVSDEILFQIYQPREPLHFSKFLDPDFQPSCSEVDLIGFVVSVVKKTGLAPFVYLSDECYNLLAIKFWIDLNEDIIKPHMLIAASNLQWRPESKSGLLTLFAGDFSVFSASPKEGHFQETFNKMKNTVENIDILCNEAENKLMHILHANDPKWSTPTKDCTSGPYTAQIIPGTGNKLLMSSPNCEIYYQSPLSLCMAKRKSVSTPVSAQMTSKSCKGEKEIDDQKNCKKRRALDFLSRLPLPPPVSPICTFVSPAAQKAFQPPRSCGTKYETPIKKKELNSPQMTPFKKFNEISLLESNSIADEELALINTQALLSGSTGEKQFISVSESTRTAPTSSEDYLRLKRRCTTSLIKEQESSQASTEECEKNKQDTITTKKYI</sequence>
        <xref id="P51587"/>
        <matches>
...
            <hmmer3-match score="341.9" evalue="0.0">
                <signature name="BRCA-2_helical" desc="BRCA2, helical" ac="PF09169">
                    <entry type="DOMAIN" name="DNA_recomb/repair_BRCA2_hlx" desc="DNA recombination/repair protein BRCA2, helical domain" ac="IPR015252">
                        <go-xref id="GO:0006310" db="GO"/>
                        <go-xref id="GO:0003697" db="GO"/>
                        <go-xref id="GO:0000724" db="GO"/>
                        <go-xref id="GO:0005634" db="GO"/>
                        <go-xref id="GO:0007090" db="GO"/>
                    </entry>
                    <models>
                        <model name="BRCA-2_helical" desc="BRCA2, helical" ac="PF09169"/>
                    </models>
                    <signature-library-release version="26.0" library="PFAM"/>
                </signature>
                <locations>
                    <hmmer3-location env-start="2479" env-end="2667" hmm-length="0" hmm-end="195" hmm-start="1" evalue="8.8E-102" score="0.0" end="2667" start="2479"/>
                </locations>
            </hmmer3-match>
...
            <superfamilyhmmer3-match evalue="0.0">
                <signature name="BRCA2 helical domain" ac="SSF81872">
                    <entry type="DOMAIN" name="DNA_recomb/repair_BRCA2_hlx" desc="DNA recombination/repair protein BRCA2, helical domain" ac="IPR015252">
                        <go-xref id="GO:0006310" db="GO"/>
                        <go-xref id="GO:0003697" db="GO"/>
                        <go-xref id="GO:0000724" db="GO"/>
                        <go-xref id="GO:0005634" db="GO"/>
                        <go-xref id="GO:0007090" db="GO"/>
                    </entry>
                    <models>
                        <model name="BRCA2 helical domain" ac="0039279"/>
                        <model name="BRCA2 helical domain" ac="0040951"/>
                    </models>
                    <signature-library-release version="1.75" library="SUPERFAMILY"/>
                </signature>
                <locations>
                    <superfamilyhmmer3-location end="2668" start="2479"/>
                </locations>
            </superfamilyhmmer3-match>
...
        </matches>
    </protein>
</protein-matches>
```

## Generic Feature Format Version 3 (GFF3)

The GFF3 format is a flat tab-delimited file, which is much richer then the TSV output format. It allows you to trace back from matches to predicted proteins and to nucleic acid sequences. It also contains a FASTA format representation of the predicted protein sequences and their matches. You will find a documentation of all the columns and attributes used on http://www.sequenceontology.org/gff3.shtml.

### Example Output

```
##gff-version 3
##feature-ontology http://song.cvs.sourceforge.net/viewvc/song/ontology/sofa.obo?revision=1.269
##sequence-region AACH01000027 1 1347
##seqid|source|type|start|end|score|strand|phase|attributes
AACH01000027	provided_by_user	nucleic_acid	1	1347	.	+	.	Name=AACH01000027;md5=b2a7416cb92565c004becb7510f46840;ID=AACH01000027
AACH01000027	getorf	ORF	1	1347	.	+	.	Name=AACH01000027.2_21;Target=pep_AACH01000027_1_1347 1 449;md5=b2a7416cb92565c004becb7510f46840;ID=orf_AACH01000027_1_1347
AACH01000027	getorf	polypeptide	1	449	.	+	.	md5=fd0743a673ac69fb6e5c67a48f264dd5;ID=pep_AACH01000027_1_1347
AACH01000027	Pfam	protein_match	84	314	1.2E-45	+	.	Name=PF00696;signature_desc=Amino acid kinase family;Target=null 84 314;status=T;ID=match$8_84_314;Ontology_term="GO:0008652";date=15-04-2013;Dbxref="InterPro:IPR001048","Reactome:REACT_13"
##sequence-region 2
...
>pep_AACH01000027_1_1347
LVLLAAFDCIDDTKLVKQIIISEIINSLPNIVNDKYGRKVLLYLLSPRDPAHTVREIIEV
LQKGDGNAHSKKDTEIRRREMKYKRIVFKVGTSSLTNEDGSLSRSKVKDITQQLAMLHEA
GHELILVSSGAIAAGFGALGFKKRPTKIADKQASAAVGQGLLLEEYTTNLLLRQIVSAQI
LLTQDDFVDKRRYKNAHQALSVLLNRGAIPIINENDSVVIDELKVGDNDTLSAQVAAMVQ
ADLLVFLTDVDGLYTGNPNSDPRAKRLERIETINREIIDMAGGAGSSNGTGGMLTKIKAA
TIATESGVPVYICSSLKSDSMIEAAEETEDGSYFVAQEKGLRTQKQWLAFYAQSQGSIWV
DKGAAEALSQYGKSLLLSGIVEAEGVFSYGDIVTVFDKESGKSLGKGRVQFGASALEDML
RSQKAKGVLIYRDDWISITPEIQLLFTEF
...
>match$8_84_314
KRIVFKVGTSSLTNEDGSLSRSKVKDITQQLAMLHEAGHELILVSSGAIAAGFGALGFKK
RPTKIADKQASAAVGQGLLLEEYTTNLLLRQIVSAQILLTQDDFVDKRRYKNAHQALSVL
LNRGAIPIINENDSVVIDELKVGDNDTLSAQVAAMVQADLLVFLTDVDGLYTGNPNSDPR
AKRLERIETINREIIDMAGGAGSSNGTGGMLTKIKAATIATESGVPVYICS
```

## Scalable Vector Graphics (SVG) and HyperText Markup Language (HTML)

InterProScan 5 outputs a single HTML/SVG file for each protein sequence analysed.  The HTML/SVG file(s) are compressed into a single gzipped tar archive (or "tarball") that includes the resources (images, Javascript, style etc) to render the pages/images in a browser or image viewer.  (Note that from version 5RC4, the SVG format has no external dependencies.)

The tarball will be named something similar to:

```
base_output_file_name.html.tar.gz OR base_output_file_name.svg.tar.gz
```

To access the HTML pages/SVG images, unzip the tarball using a command like:

```
tar -xvzf base_output_file_name.html(svg).tar.gz
```

You can then open the unzipped HTML/SVG files in any browser or image viewer (for SVG).

### Example Output
<img src='http://interproscan.googlecode.com/files/P51587.svg.png' alt='SVG example output' />

## Nucleic acid sequences scan

### The Open Reading Frame prediction tool

InterProScan 5 takes advantage of the Open Reading Frame (ORF) prediction tool [Emboss getorf](http://emboss.sourceforge.net/apps/cvs/emboss/apps/getorf.html). The getorf application itself and all of its dependencies are  integrated in InterProScan. You do not need to install the Emboss package on your own, but you may use a local installation if you wish.

If you want to use a local installation you must edit the interproscan.sh script.  This script sets 2 environment variables for Emboss getorf.  Set these to the correct paths for your installation of Emboss.

```
# set environment variables for getorf
export EMBOSS_ACDROOT=bin/nucleotide
export EMBOSS_DATA=bin/nucleotide
```

### Supported FASTA defline formats

As InterProScan 5 makes usage of the protein prediction tool **EMBOSS getOrf** it needs to follow the common pattern for FASTA deflines (How to define everything after ">"), which is also described on Wikipedia:

http://en.wikipedia.org/wiki/FASTA_format

Everything before the first whitespace will be recognised as the identifier and everything afterwards will be considered to be the description.

```
>UniqueIdentifier Description
```

InterProScan 5 also supports UniProt (http://www.uniprot.org/help/fasta-headers) and NCBI (http://blast.ncbi.nlm.nih.gov/blastcgihelp.shtml) specific header formats, as getOrf does, such as:
```
>gi|129295|sp|P01013|OVAX_CHICK GENE X PROTEIN (OVALBUMIN-RELATED)
```
```
>db|UniqueIdentifier|EntryName ProteinName OS=OrganismName[ GN=GeneName]PE=ProteinExistence SV=SequenceVersion (UniProtKB)
```

### How can I scan nucleic acid sequences in InterProScan 5?

As an example, run the following command:
```
./interproscan.sh -t n -i /path/to/nucleic_acid_sequences.fasta 
```

### Which output formats are supported?

Supported output formats are GFF3 and XML, which allow you to trace back from the match to the position inside your nucleic acid sequence. Other InterProScan 5 output formats like SVG,HTML and TSV are not available for nucleic acid sequence analysis.

### Redundant sequences and identifiers in your FASTA file

InterProScan 5 is able to handle FASTA file entries with the same sequence, but different identifiers. For instance you have the following 2 sequences in your input file:
```
>sequence_1
ABC
>sequence_2
ABC
```
InterProScan 5 will condense these into a single sequence with two identifier cross-references in the XML output file:
```
<nucleotide-sequence>
        <sequence md5="e9b174d63adc63bab79c90fdbc8d1670">ABC</sequence>
        <xref id="sequence_1"/>
        <xref id="sequence_2"/>
        <orf strand="SENSE" start="1" end="3">
...
```
and in the GFF3 output:
```
##sequence-region sequence_1|sequence_2 1 3
sequence_1|sequence_2	provided_by_user	nucleic_acid	1	3
...
```

Entries with the same identifier and the same sequence will be merged into one.

Please note: non unique identifiers are not supported. InterProScan 5 will exit (with exit code 0) and will print out a list of all non unique identifiers.

## Installing a Local InterProScan 5 Lookup Service

**Since InterProScan 5RC6**

InterProScan 5 now checks if the lookup server is synchronized with the version of InterProScan 5 that you are running. If the versions are not synchronised InterProScan 5 will exit, with an error message explaining how to sort the problem. This ensures that the lookup service will not return out of date or otherwise incorrect matches.

Improved fault tolerance. If the lookup service is unavailable InterProScan5 will not exit, it will display a warning message and continue to run locally

**Since InterProScan 5RC3**

You can now download and install the InterProScan 5 lookup service locally.

This offers you several advantages:
  * Control over the version of the lookup service - if you choose to upgrade InterProScan 5 less frequently than the release cycle, you can ensure that you are using a lookup service that is synchronized with the version of InterProScan 5 that you are running.
  * A dedicated service.  You will not be competing with other users for access to the service.
  * Control over the scale of the service.  The service is extremely responsive (a few milliseconds per sequence request) and a single web server will cope with a high load, however if you expect to put the service under a very high load, you may chose to run the service in parallel on multiple machines, potentially with load balancing.
  * Run the service behind your firewall for maximum security.

The lookup service is run using the [Jetty](http://jetty.codehaus.org/jetty/) web server.

To make it as easy as possible for you to run the web service, with little or no setup, Jetty is run and configured using the [Simplericity Jetty Console](http://simplericity.com/2009/11/10/1257880778509.html).

## System Requirements

Because of the very large size of the Berkeley database used by the Lookup Service, you are recommended to observe the following minimum requirements:

  * Recommended minimum 2 cores (processors).
  * 4GB RAM (of which > 2GB will consumed by the service when you run it).
  * An installation of Java, minimum version 6.

## Obtaining the Lookup Service

This service is a very large download:
  * The tar.gz file is 21 GB.
  * Uncompressed it will consume 64 GB.

You are **strongly recommended** to check the md5 checksum (as described below) to ensure that the file has been downloaded correctly.

```
# Create and enter a suitable directory
mkdir i5_lookup_service
cd i5_lookup_service

# Download the tarball and the MD5 file.
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/lookup_service_43.1.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/lookup_service_43.1.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c lookup_service_43.1.tar.gz.md5
# Must return *lookup_service_43.1.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/lookup_service_43.1.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC7/lookup_service_43.1.tar.gz))

Extract the tarball:

```
tar -pxvzf lookup_service_43.1.tar.gz

# where:
#     p = preserve the file permissions
#     x = extract files from an archive
#     v = verbosely list the files processed
#     z = filter the archive through gzip
#     f = use archive file
```

The service can be run in one of two ways:

### Run with graphical user interface (to set port number)

If you are running it on a machine with a desktop interface and just want to test the lookup service, a simple user interface is included to allow you to set the port number to run the service.

Note that in the example below, the memory available to Java has been set to 2000MB (using the `-Xmx2000m` switch).  This is recommended as a good starting value - you may choose to set this higher if the service will be used heavily. (Maximum recommended value 3500m).

```
cd lookup_service_43.1
java -Xmx2000m -jar server-5RC7-jetty-console.war
```

After a few seconds delay, a window will open as follows:

![http://interproscan.googlecode.com/svn/trunk/core/precalcmatches/server/src/main/resources/i5_match_lookup_splash_screen.jpg](http://interproscan.googlecode.com/svn/trunk/core/precalcmatches/server/src/main/resources/i5_match_lookup_splash_screen.jpg)

Set the port number as required and click the "Start" button to start the web service running.

### Run "Headless" (no graphical user interface)

It is most likely that you will want to run the lookup service "headless", i.e. purely as a command line tool.  In this case, the port number and other options can be passed in on the command line as follows:

Note that in the example below, the memory available to Java has been set to 2000MB (using the `-Xmx2000m` switch).  This is recommended as a good starting value - you may choose to set this higher if the service will be used heavily. (Maximum recommended value 3500m).

```
cd lookup_service_43.1
java -Xmx2000m -jar server-5RC7-jetty-console.war  [--option=value] [--option=value]
```

Where options include:

```
Options:
 --sslProxied        - Running behind an SSL proxy
 --port n            - Create an HTTP listener on port n (default 8080)
 --bindAddress addr  - Accept connections only on address addr (default: accept on any address)
 --forwarded         - Set reverse proxy handling using X-Forwarded-For headers
 --contextPath /path - Set context path (default: /)
 --headless          - Don't open graphical console, even if available
 --help              - Print this help message
 --tmpDir /path      - Temporary directory, default is /tmp
```

**NOTE** However you run the service, it will take in the region of 1 or 2 minutes to start up.  This is to allow indexing of the Berkeley database, upon which the service runs.

## Testing the service

Open a browser and use a query such as:

```
http://localhost:8080/matches?md5=2E38C8D754C63117A4FA5F5E44F2194E
```

You will need to modify the server name ("localhost" in this example) and the server port number so they are the same as your settings.

This should return an XML file containing match data (you may need to "view source" on your browser to see this properly).

## Configure InterProScan 5 to use your local lookup service

To configure your local installation of InterProScan 5 to use your lookup service, edit the `interproscan.properties` file and set the property `precalculated.match.lookup.service.url` to point to your service.

**For example**, if you are running the server on a machine named **lookup** on **port 8080**, you should set the property as follows:

```
precalculated.match.lookup.service.url=http://lookup:8080
```

You can also substitute the server name with an IP address if necessary.

### Running InterProScan 5 in Cluster Mode

This documentation should be read in conjunction with the information on the page [Running InterProScan 5](https://code.google.com/p/interproscan/wiki/i5RC6HowToRun).

Starting with version RC4 it is possible to run InterProScan 5 in cluster mode using Java Message Service. Currently we support  [Load Sharing Facility (LSF)](http://en.wikipedia.org/wiki/Platform_LSF) and [Sun Grid Engine](http://en.wikipedia.org/wiki/Oracle_Grid_Engine) (SGE) now known as Oracle Grid Engine. InterProScan 5 has been tested on SGE 8.1.2 running 64 bit linux.

You can configure InterProScan 5 to run on other clusters by changing the submission commands below.

In the cluster mode, InterProScan 5 activates a master/worker parallelisation mode which takes advantage of your cluster capabilities to distribute  the analysis components on the cluster making your job complete faster.


### Initial Setup

Before running InterProScan 5 in cluster mode, the following configuration **must** be completed correctly for your cluster setup.

Edit the `interproscan.properties` file.

Add or modify the properties below appropriately for your cluster.

Note - you **must** set the submission command including the  'QUEUE\_NAME' correctly for your LSF or SGE cluster.

If you are in any doubt about any of these settings, you should consult the systems administrator who maintains your cluster.

```
#Specify your cluster (LSF, SGE or any other cluster)
grid.name=lsf
#grid.name=other-cluster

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
```

#### Cluster submission commands
On your cluster the following submission command properties should be configured. LSF example:
```
#Grid submission commands (e.g. LSF bsub or SGE qsub) for starting remote workers
#The following 2 commands are used by the master to spawn normal or high memory workers
grid.master.submit.command=bsub -q QUEUE_NAME
grid.master.submit.high.memory.command=bsub -q QUEUE_NAME -M 8192

#The following 2 commands are used by workers to spawn normal or high memory workers
grid.worker.submit.command=bsub -q QUEUE_NAME
grid.worker.submit.high.memory.command=bsub -q QUEUE_NAME -M 8192

#network growth
#if the main/master !InterProScan job runs on a submission node and other nodes cannot submit jobs set max.tier.depth to 1 else it can be greater than 1

max.tier.depth=1

```

SGE equivalent:
```
grid.master.submit.command=qsub -cwd -V -b y -N i5t1worker
grid.master.submit.high.memory.command=qsub -cwd -V -b y -N i5t1hmworker

grid.worker.submit.command=qsub -cwd -V -b y -N i5t2worker
grid.worker.submit.high.memory.command=qsub -cwd -V -b y -N i5t2hmworker
```

We would like to recommend to read the SGE manual (http://gridscheduler.sourceforge.net/htmlman/htmlman1/qsub.html) for the different qsub options.

**Note** The SGE cluster mode is a new feature that has not been tested extensively and we would welcome any  [Feedback](InterProScan5Feedback.md) you may have.

### Example Usage on an LSF, SGE and other clusters

To enable InterProScan 5 to "farm out" analysis components on LSF, it is necessary to run the `interproscan.sh` script with the `-mode cluster` switch.  This turns on the ability for the "master" to create child "worker" processes on the cluster that are able to take analysis steps from the master and run them remotely.

As an example:

```
./interproscan.sh -mode cluster -clusterrunid uniqueName -i /path/to/sequences.fasta -b /path/to/output_file

```

**Please note**, in cases where the main (master) InterProScan jvm dies unexpectedly you might still see workers running, but they will shutdown as soon as they reach their maximum idle time.

### clusterrunid

`--clusterrunid` (alias `-crid`) is a **mandatory** option that takes an argument.

This can be used for monitoring your distributed jobs within a single run. On  LSF clusters, the value for `--clusterrunid` is passed as the  LSF project option **-P**.

In cluster mode InterProScan 5 spawns new "worker" Java processes according to the volume of analysis that needs to be performed.{{{

## Running InterProScan 5 in CONVERT mode

The convert mode is designed to work only for XML documents created with the same version. This makes sure we can introduce new schema updates in the future. However the XML schema is stable and will only change, if we need to add new features for instance.

You can use InterProScan 5's CONVERT mode to reformat your XML result file into any other possible output format (TSV, GFF3, SVG and HTML). For compatibility reasons you can also convert XML results into InterProScan 4.8 raw format. This will give our users enough time to migrate their pipeline to InterProScan 5.

**Please note** it is NOT possible to reformat any non-XML format. XML is the richest data type and is therefore the only format which allows us to produce any other format of interest.

To enable InterProScan 5 to run in CONVERT mode you need to set the mode option to 'CONVERT'.

### Usage instructions

```
./interproscan.sh -mode convert
```

You will see the following usage instructions:

```
Welcome to InterProScan v5 CONVERT mode.
usage: java -XX:+UseParallelGC -XX:+AggressiveOpts
            -XX:+UseFastAccessorMethods -Xms512M -Xmx2048M -jar
            interproscan-5.jar

Please give us your feedback by sending an email to
interhelp@ebi.ac.uk
 -b,--output-file-base <OUTPUT-FILE-BASE>   Optional, base output
                                            filename.  Note that this
                                            option and the --outfile (-o)
                                            option are mutually exclusive.
                                            The appropriate file extension
                                            for the output format(s) will
                                            be appended automatically. By
                                            default the input file
                                            path/name will be used.
 -d,--output-dir <OUTPUT-DIR>               Optional, output directory.
                                            Note that this option and the
                                            --outfile (-o) option or the
                                            --output-file-base (-b) option
                                            are mutually exclusive. The
                                            appropriate file extension for
                                            the output format(s) will be
                                            appended automatically. By
                                            default the input file
                                            path/name will be used.
 -f,--formats <OUTPUT-FORMATS>              Optional, case-insensitive,
                                            comma separated list of output
                                            formats. Available formats are
                                            TSV, GFF3 (default set) and
                                            RAW (InterProScan 4 TSV),
                                            HTML, SVG.
 -i,--xml <XML-FILE-PATH>                   Mandatory, path to the IMPACT
                                            XML file that should be loaded
                                            and converted.
 -o,--outfile <EXPLICIT_OUTPUT_FILENAME>    Optional explicit output file
                                            name.  Note that this option
                                            and the --output-file-base
                                            (-b) option are mutually
                                            exclusive. If this option is
                                            given, you MUST specify a
                                            single output format using the
                                            -f option.  The output file
                                            name will not be modified.
                                            Note that specifying an output
                                            file name using this option
                                            OVERWRITES ANY EXISTING FILE.
 -T,--tempdir <TEMP-DIR>                    Optional, specify temporary
                                            file directory. The default
                                            location is /temp.
Copyright (c) EMBL European Bioinformatics Institute, Hinxton, Cambridge,
UK. (http://www.ebi.ac.uk) The InterProScan software itself is provided
under the Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0.html). Third party components
(e.g. member database binaries and models) are subject to separate
licensing - please see the individual member database websites for
details.
```

### Example Usage

```
./interproscan.sh -mode convert -f tsv,gff3,svg -i /path/to/impact.xml -b /path/to/output_file_basename
```

### Related issues

  * Issue 27 (on Google Code)

## Providing your Feedback

### Support Requests

**Support requests** should be sent by using [EBI Support & Feedback](http://www.ebi.ac.uk/support/interproscan).  We will endeavour to respond to support requests as quickly as possible.

### General discussion and suggestions

Mail your comments and suggestions about InterProScan 5 to [interhelp@ebi.ac.uk](mailto:interhelp@ebi.ac.uk)

**Note**: You can also use [EBI's Support & Feedback](http://www.ebi.ac.uk/support/interproscan) to send your comments and suggestions.

# Open issues in InterProScan 5 RC7

We are aware of the following issues in 5RC7 which will be fixed as soon as possible.

### 1. Unsupported FASTA header (defline) identifiers (Issue 13 (on Google Code))

Identifiers which includes periods (.) followed by a number are treated as identifier and version number. Some formats include periods as part of the identifier, which is not interpreted correctly by RC5. We have also noticed cases where underscores in the defline causes InterProScan 5 to die. This mainly happens if you run InterProScan 5 against nucleic acid sequence.

### 2. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

### 3. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan.

### 4. Problems with non-FASTA input

Non-FASTA input sequences are not supported and could cause InterProScan to hang. This will be fixed from next release on.

### 5. Workers occasionally not stopping on the cluster
This only effects the CLUSTER mode. If for some reason workers lose connections to the master or other workers they might hang around without stopping. In such cases you have to stop them manually.

