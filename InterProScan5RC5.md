## Introduction

### What is InterProScan?
[InterPro](http://www.ebi.ac.uk/interpro/) is a database which integrates together predictive information about proteins' function from a number of partner resources, giving an overview of the families that a protein belongs to and the domains and sites it contains.

Users who have novel nucleotide or protein sequences that they wish to functionally characterise can use the software package InterProScan to run the scanning algorithms from the InterPro database in an integrated way.  Sequences are submitted in FASTA format. Matches are then calculated against all of the required member database's signatures and the results are then output in a variety of formats.

### Supported Platforms

  * 32 bit Linux
  * 64 bit Linux

_There are no versions planned for_ **Windows** or **Apple (MAC OS X)** _operating systems._

This is due to constraints in the various third-party binaries that InterProScan runs.

### New in Release Candidate 5

  * Synchronized with InterPro version 41.0
    * Gene3d - updated to version 3.5.0
    * PIRSF - updated to version 2.83
    * Prosite profiles and patterns - updated to version 20.89
  * Support for job distribution on LSF clusters (v8 or earlier)
  * Amino acid sequences which contain translation stops are not considered to be valid input and will cause InterProScan to exit. If you have asterisks in your sequence as a consequence of using a coding sequence prediction algorithm, we suggest that you either:
    * i) use InterProScan's natively provided ORF translation facility (based on getorf), which gives you the added advantage of being able to map back your predictions to the original nucleotide sequence
    * ii) split your peptides into separate fasta sequences, with unique headers, so that the asterisks are removed and each subsequence is uniquely identified.
> Inclusion of asterisks in a sequence cause some of InterProScan's member database applications to behave strangely and are not guaranteed to produce correct results, so this is why InterProScan5 will fail when it encounters them.

### How is InterProScan 5 different to InterProScan 4?
InterProScan 5  differs from [InterProScan v4.x](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/index.html) in the following ways:

  * New analysis type: [Phobius](http://phobius.sbc.su.se/) for transmembrane and signal peptide prediction
  * New feature: ability to map InterPro results back to the original nucleotide sequences that were submitted
  * New feature: option to look up biological pathways that the protein is potentially involved in
  * New output formats: "IMPACT" XML format and GFF3.0
  * Improved graphical (HTML and SVG) representations of the protein matches

#### LSF Cluster users

Interproscan 5 allows components of the analysis to be farmed out on an LSF cluster.
Full details of this can be found in [Running on an LSF Cluster](i5RC5_Appendix_A_Cluster_Mode.md)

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

  1. [Install the core InterProScan software](i5RC5HowToObtainingACopy#1._Obtaining_the_core_InterProScan_software.md)
  1. [Install Panther Models](i5RC5HowToObtainingACopy#2._Installing_Panther_Models.md)
  1. [Install/configure the  Pre-calculated Match Lookup Service](i5RC5HowToObtainingACopy#3._Using_the_Pre-calculated_Match_Lookup_Service.md)

### 1. Obtaining the core InterProScan software

The compressed distribution is approximately 3.2GB and expands to approximately 10GB.

Note that the 32 bit distribution will not work on 64 bit Linux and vice versa.

#### 32 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC5-32-bit.tar.gz.md5
# Must return *interproscan-5-RC5-32-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```



(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz))

#### 64 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC5-64-bit.tar.gz.md5
# Must return *interproscan-5-RC5-64-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz))

As the compressed file is very large, it is **strongly recommended** that you use md5sum to check that the file has been downloaded without errors, as described above.

Extract the tar ball:

```
tar -pxvzf interproscan-5-RC5-*-bit.tar.gz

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

  * RC5 includes the **same version of Panther as RC2, RC3 and RC4**, so you can avoid re-downloading if you already have this version.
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
  * **either** [download and install the InterProScan 5 lookup service](i5RC5LocalLookupService.md) locally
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
interproscan-5-dev@googlegroups.com
 -appl,--applications <ANALYSES>            Optional, comma separated list
                                            of analyses.  If this option
                                            is not set, ALL analyses will
                                            be run.
 -b,--output-file-base <OUTPUT-FILE-BASE>   Optional, base output
                                            filename.  Note that this
                                            option and the --outfile (-o)
                                            option are mutually exclusive.
                                            The appropriate file extension
                                            for the output format(s) will
                                            be appended automatically. By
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
                                            TSV, XML, GFF3, HTML and SVG.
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
 -pa,--pathways                             Optional, switch on look up of
                                            corresponding Pathway
                                            annotation (IMPLIES -iprlookup
                                            option)
 -T,--tempdir <TEMP-DIR>                    Optional, specify temporary
                                            file directory. The default
                                            location is /temp.
 -t,--seqtype <SEQUENCE-TYPE>               Optional, the type of the
                                            input sequences (dna/rna (n)
                                            or protein (p)).  The default
                                            sequence type is protein.
 -mode                                      Optional. The default mode is
                                            standalone, which can be 
                                            changed to cluster mode.                                         
Copyright (c) EMBL European Bioinformatics Institute, Hinxton, Cambridge,
UK. (http://www.ebi.ac.uk) The !InterProScan software itself is provided
under the Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0.html). Third party components
(e.g. member database binaries and models) are subject to separate
licensing - please see the individual member database websites for
details.
Available analyses:
                ProDom-2006.1 : ProDom is a comprehensive set of protein domain families automatically generated from the UniProt Knowledge Database.
                  Panther-7.2 : The PANTHER (Protein ANalysis THrough Evolutionary Relationships) Classification System is a unique resource that classifies genes by their functions, using published scientific experimental evidence and evolutionary relationships to predict function even in the absence of direct experimental evidence.
                    SMART-6.2 : SMART allows the identification and analysis of domain architectures based on Hidden Markov Models or HMMs
        PrositeProfiles-20.89 : PROSITE consists of documentation entries describing protein domains, families and functional sites as well as associated patterns and profiles to identify them
                 TIGRFAM-12.0 : TIGRFAMs are protein families based on Hidden Markov Models or HMMs
        PrositePatterns-20.89 : PROSITE consists of documentation entries describing protein domains, families and functional sites as well as associated patterns and profiles to identify them
                   PfamA-26.0 : A large collection of protein families, each represented by multiple sequence alignments and hidden Markov models (HMMs)
             SuperFamily-1.75 : SUPERFAMILY is a database of structural and functional annotation for all proteins and genomes.
                  PRINTS-42.0 : A fingerprint is a group of conserved motifs used to characterise a protein family
                 Gene3d-3.5.0 : Structural assignment for whole genes and genomes using the CATH domain structure database
                   PIRSF-2.83 : The PIRSF concept is being used as a guiding principle to provide comprehensive and non-overlapping clustering of UniProtKB sequences into a hierarchical order to reflect their evolutionary relationships.
              HAMAP-201207.04 : High-quality Automated and Manual Annotation of Microbial Proteomes
                    Coils-2.2 : Prediction of Coiled Coil Regions in Proteins

Deactivated analyses:
    SignalP-GRAM_POSITIVE-4.0 : Analysis SignalP-GRAM_POSITIVE-4.0 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.4.0.path
    SignalP-GRAM_NEGATIVE-4.0 : Analysis SignalP-GRAM_NEGATIVE-4.0 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.4.0.path
              SignalP-EUK-4.0 : Analysis SignalP-EUK-4.0 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.4.0.path
                 Phobius-1.01 : Analysis Phobius-1.01 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.phobius.pl.path.1.01
                   TMHMM-2.0c : Analysis TMHMM-2.0c is deactivated, because the following parameters are not set in the interproscan.properties file: binary.tmhmm.path
```

### InterProScan 5 test run

This distribution of InterProScan 5 provides a set of protein test sequences, which you can use to check how InterProScan 5 behaves on your system. Run the following command:

```
./interproscan.sh -i test_proteins.fasta -f tsv
```

**What should you get?**

InterProScan 5 should run through properly without any warnings and it will create a TSV output file containing several member database matches, including Gene3d, PIRSF etc.


### Command-line options

#### -dp / --disable-precalc (optional)

This command option turns off use of the pre-calculated match lookup service, allowing you to choose whether to use this service at run time.

#### -appl / --applications _application\_name_ (optional)

By default, **all** available analyses are run, however if you wish to restrict to a single analysis, use the **-appl** option.  The argument to the **-appl** option should be one of the analyses named at the bottom of the usage instructions.  For example:

```
./interproscan.sh -appl PfamA -i /path/to/sequences.fasta
```

If you wish to specifically run two or more analyses you can include multiple **-appl** arguments:

```
./interproscan.sh -appl PfamA -appl PRINTS -i /path/to/sequences.fasta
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

In this version you can retrieve output in any of the following four formats:

  * TSV: a simple tab-delimited file format
  * XML: the new "IMPACT" XML format.
  * GFF: The [GFF 3.0](http://gmod.org/wiki/GFF#GFF3_Format) format
  * HTML: An HTML representation of the protein matches
  * SVG: An SVG representation of the protein matches

By default InterProScan 5 will output match data in **TSV, XML** and **GFF3**  for protein sequences. For nucleotide sequences the default output formats are **XML and GFF3** only _(TSV and HTML outputs are not valid for this sequence type)_. You can override the default output formats using the **-f** option, e.g.:

```
./interproscan.sh -f XML -f HTML -i /path/to/sequences.fasta -b /path/to/output_file
```
or
```
./interproscan.sh -f XML, HTML -i /path/to/sequences.fasta -b /path/to/output_file
```

These two equivalent commands will output the results in XML format and HTML format.

#### TSV Output

The TSV format presents the match data in columns as follows:

  1. Protein Accession
  1. Sequence MD5 digest
  1. Sequence Length
  1. Analysis (e.g. Pfam / PRINTS)
  1. Signature Accession
  1. Signature Description
  1. Start location
  1. Stop location
  1. Score
  1. Status
  1. Date

#### HTML/SVG Output

InterProScan 5 outputs a single HTML/SVG file for each protein sequence analysed.  The HTML/SVG file(s) are compressed into a single gzipped tar archive (or "tarball") that includes the resources (images, Javascript, style etc) to render the pages/images in a browser or image viewer.  (Note that from version 5RC4, the SVG format has no external dependencies.)

The tarball will be named similar to:

```
base_output_file_name.html.tar.gz OR base_output_file_name.svg.tar.gz
```

To access the HTML pages/SVG images, unzip the tarball using a command similar to:

```
tar -xvzf base_output_file_name.html(svg).tar.gz
```

You can then open the unzipped HTML/SVG files in any browser or image viewer (for SVG).


---


### Optional Configuration

#### Working directory for temporary files

There is a second way of changing temporary/working directory beyond the -T option (where fasta files, binary output etc. are written to).  You can do this by editing the **interproscan.properties** file and change the path for the property:

```
temporary.file.directory=temp/[UNIQUE]
```

**NOTE**: Leave **/[!UNIQUE]** on the end - this is replaced with a timestamped / unique directory for each run.  This directory is cleaned up and deleted at the end of each run of InterProScan 5.

#### Using the Pre-calculated Match Lookup Service

The pre-calculated match lookup web service is able to provide matches to more than 30 million protein sequences, including all of the sequence in UniProtKB. InterProScan 5 uses this service to retrieve pre-calculated matches, reducing the need for compute on your server and speeding up the response time.

As this is a web service, your servers will need to have external access to http://www.ebi.ac.uk to use it.  If you are behind a firewall that prevents such access and you are unable to configure access, you can turn off use of this service.  We expect to be able to provide this service for local installation in the future to mitigate firewall issues and to ensure version compatibility - please email [interhelp@ebi.ac.uk](mailto:interhelp@ebi.ac.uk) to register your interest.

By default, your installation of InterProScan 5 will attempt to use the Pre-calculated match lookup service.  To turn off use of the service, either use the -dp command line option, or edit **interproscan.properties** and comment out`*` or delete the following line, near the bottom of the file:

```
precalculated.match.lookup.service.url=http://www.ebi.ac.uk/interpro/match-lookup
```

**`*`(To comment the line out, add a # to the start of the line.)**

It is important to note that the running version of the Pre-calculated match lookup service will be synchronized with the currently available version of InterProScan 5.  In future we will be providing a downloadable version of the match lookup service that can be installed and run locally so you can run an older version of InterProScan 5 with a matching lookup service.

### Running InterProScan 5RC5 on an LSF Cluster
Please see [Appendix A](RC5_Appendix_A_LSF.md)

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
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/lookup_service_41.0.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/lookup_service_41.0.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c lookup_service_41.0.tar.gz.md5
# Must return *lookup_service_41.0.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/lookup_service_41.0.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/lookup_service_41.0.tar.gz))

Extract the tarball:

```
tar -pxvzf lookup_service_41.0.tar.gz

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
cd lookup_service_41.0
java -Xmx2000m -jar server-5RC5-jetty-console.war
```

After a few seconds delay, a window will open as follows:

![http://interproscan.googlecode.com/svn/trunk/core/precalcmatches/server/src/main/resources/i5_match_lookup_splash_screen.jpg](http://interproscan.googlecode.com/svn/trunk/core/precalcmatches/server/src/main/resources/i5_match_lookup_splash_screen.jpg)

Set the port number as required and click the "Start" button to start the web service running.

### Run "Headless" (no graphical user interface)

It is most likely that you will want to run the lookup service "headless", i.e. purely as a command line tool.  In this case, the port number and other options can be passed in on the command line as follows:

Note that in the example below, the memory available to Java has been set to 2000MB (using the `-Xmx2000m` switch).  This is recommended as a good starting value - you may choose to set this higher if the service will be used heavily. (Maximum recommended value 3500m).

```
cd lookup_service_41.0
java -Xmx2000m -jar server-5RC5-jetty-console.war  [--option=value] [--option=value]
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

### Running InterProScan 5 in Cluster (LSF) Mode

This documentation should be read in conjunction with the information on the page [Running InterProScan 5](https://code.google.com/p/interproscan/wiki/i5RC5HowToRun).

Starting with version RC4 it is possible to run InterProScan 5 in cluster mode using Java Message Service. Currently we support [Load Sharing Facility (LSF)](http://en.wikipedia.org/wiki/Platform_LSF). InterProScan 5 has been tested on Platform LSF 8.0.1 running 64 bit linux.

In the cluster mode, InterProScan 5 activates a master/worker parallelisation mode which takes advantage of your cluster capabilities to distribute  the analysis components on the cluster making your job complete faster.


### Initial Setup

Before running InterProScan 5 in cluster mode, the following configuration **must** be completed correctly for your cluster setup.

Edit the `interproscan.properties` file.

Add or modify the properties below appropriately for your cluster.

Note - you **must** set the 'QUEUE\_NAME' correctly for your LSF cluster.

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

#LSF bsub commands
#The following 2 bsub commands are used by workers to spawn normal or high memory workers
grid.lsf.worker.command=bsub -q QUEUE_NAME -M 2048 -J i5t2worker
grid.lsf.worker.high.memory.command=bsub -q QUEUE_NAME -M 4096 -J i5t2hmworker
#The following 2 bsub commands are used by the master to spawn normal or high memory workers
grid.lsf.master.command=bsub -q QUEUE_NAME -M 2048 -J i5t1worker
grid.lsf.master.high.memory.command=bsub -q QUEUE_NAME -M 4096 -J i5t1hmworker


```

### Example Usage on an LSF cluster

To enable InterProScan 5 to "farm out" analysis components on LSF, it is necessary to run the `interproscan.sh` script with the `-mode cluster` switch.  This turns on the ability for the "master" to create child "worker" processes on the cluster that are able to take anlaysis steps from the master and run them remotely.

As an example:

```
./interproscan.sh -mode cluster -clusterrunid <uniqueName>  -i /path/to/sequences.fasta -b /path/to/output_file
```

**Please note**, in cases the master dies unexpectedly you might still see workers running, but they will shutdown as soon as they reached their maximum idle time.

### clusterrunid

`--clusterrunid` (alias `-crid`) is a **mandatory** option that takes an argument.

The LSF **bsub** command passed the value to the LSF project option **-P**.  This can be used for monitoring your distributed jobs within a single run.

In cluster mode InterProScan 5 spawns new "worker" Java processes according to the volume of analysis that needs to be performed.

## Providing your Feedback

### Support Requests

**Support requests** should be sent by using [EBI Support & Feedback](http://www.ebi.ac.uk/support/interproscan).  We will endeavour to respond to support requests as quickly as possible.

### General discussion and suggestions

Mail your comments and suggestions about InterProScan 5 to [interhelp@ebi.ac.uk](mailto:interhelp@ebi.ac.uk)

**Note**: You can also use [EBI's Support & Feedback](http://www.ebi.ac.uk/support/interproscan) to send your comments and suggestions.

# Open issues in InterProScan 5 RC5

We are aware of the following issues in RC5 which will be fixed as soon as possible.

### 1. Unsupported FASTA header (defline) identifiers

Identifiers which includes periods (.) followed by a number are treated as identifier and version number. Some formats include periods as part of the identifier, which is not interpreted correctly by RC5. We have also noticed cases where underscores in the defline causes InterProScan 5 to die. This mainly happens if you run InterProScan 5 against nucleic acid sequence.

### 2. Relative paths are not support ([Issue 8](http://code.google.com/p/interproscan/issues/detail?id=8))

Relative paths for input files (-i option) or result files (-b option) are not working. InterProScan 5 will always look into or write the results to the installation directory (location where the interproscan.sh bash script is). **Work around:** please use absolute paths.

### 3. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

### 4. The match lookup service is used for TMHMM, SignalP and Phobius by default

Unfortunately the match lookup service is used by default for TMHMM, SignalP and Phobius, even they are not supported. **Work around:** Please deactivate the match lookup service, by using the -dp option for instance.

