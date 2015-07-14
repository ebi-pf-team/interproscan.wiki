

# Introduction

InterProScan 5 can be run on several architectures, using a number of different RDBMS implementations.  Out of the box however, it is possible to run InterProScan 5 on a single machine, using the built in H2 database.

This page describes the most simple way of getting up and running with InterProScan for a _developer_, i.e. from the source code.


# Details

## Prerequisites

  * I5 will **only** run on Linux (32 or 64 bit) as the third-party binaries it uses are largely Linux only (for example HMMER3).
  * I5 has been developed to run on Java 6.
  * Use the most up-to-date version of Maven2 (**not** Maven3) to build I5.

## Obtaining / Building I5

  * Check out the latest build of InterProScan core from Subversion http://code.google.com/p/interproscan/source/browse/?#svn%2Ftrunk%2Fcore%253Fstate%253Dclosed
  * See [How to checkout from Subversion](http://code.google.com/p/interproscan/source/checkout)
  * cd into the core directory, where the master pom.xml file (Maven build file) is located.
  * Run `mvn clean install` to build and install (into your local Maven repository) all of the modules for I5.
  * Then cd into the jms-implementation directory and run `mvn clean package`

## Running I5

After you have built I5, following the procedure above, you should now change directory to:

```
cd jms-implementation/target/interproscan-5-dist
```

In this directory, you will find a file `interproscan.properties`.  This should work "out of the box", but with a very limited set of models for each member database (as included in the checkout from Subversion).  You may wish to create your own properties file, changing the paths of the member database model files to complete files for a realistic build experience.

You can run I5 using the shell script in the interproscan-5-dist directory:

```
./interproscan.sh
```

This will print out a usage message, which at the time of writing looks like this:

```
Welcome to InterProScan 5RC7.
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
Copyright (c) EMBL European Bioinformatics Institute, Hinxton, Cambridge,
UK. (http://www.ebi.ac.uk) The InterProScan software itself is provided
under the Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0.html). Third party components
(e.g. member database binaries and models) are subject to separate
licensing - please see the individual member database websites for
details.
Available analyses:
                 TIGRFAM-13.0 : TIGRFAMs are protein families based on Hidden Markov Models or HMMs
                ProDom-2006.1 : ProDom is a comprehensive set of protein domain families automatically generated from the UniProt Knowledge Database.
                  Panther-7.2 : The PANTHER (Protein ANalysis THrough Evolutionary Relationships) Classification System is a unique resource that classifies genes by their functions, using published scientific experimental evidence and evolutionary relationships to predict function even in the absence of direct experimental evidence.
                    SMART-6.2 : SMART allows the identification and analysis of domain architectures based on Hidden Markov Models or HMMs
        PrositeProfiles-20.89 : PROSITE consists of documentation entries describing protein domains, families and functional sites as well as associated patterns and profiles to identify them
        PrositePatterns-20.89 : PROSITE consists of documentation entries describing protein domains, families and functional sites as well as associated patterns and profiles to identify them
                   PfamA-26.0 : A large collection of protein families, each represented by multiple sequence alignments and hidden Markov models (HMMs)
             SuperFamily-1.75 : SUPERFAMILY is a database of structural and functional annotation for all proteins and genomes.
                  PRINTS-42.0 : A fingerprint is a group of conserved motifs used to characterise a protein family
                 Gene3d-3.5.0 : Structural assignment for whole genes and genomes using the CATH domain structure database
                   PIRSF-2.83 : The PIRSF concept is being used as a guiding principle to provide comprehensive and non-overlapping clustering of UniProtKB sequences into a hierarchical order to reflect their evolutionary relationships.
              HAMAP-201302.26 : High-quality Automated and Manual Annotation of Microbial Proteomes
                    Coils-2.2 : Prediction of Coiled Coil Regions in Proteins

Deactivated analyses:
                   TMHMM-2.0c : Analysis TMHMM-2.0c is deactivated, because the following parameters are not set in the interproscan.properties file: binary.tmhmm.path
                 Phobius-1.01 : Analysis Phobius-1.01 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.phobius.pl.path.1.01
    SignalP-GRAM_POSITIVE-4.0 : Analysis SignalP-GRAM_POSITIVE-4.0 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.4.0.path
    SignalP-GRAM_NEGATIVE-4.0 : Analysis SignalP-GRAM_NEGATIVE-4.0 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.4.0.path
              SignalP-EUK-4.0 : Analysis SignalP-EUK-4.0 is deactivated, because the following parameters are not set in the interproscan.properties file: binary.signalp.4.0.path
```

As a minimal example of a run, try:

```
./interproscan.sh -i test_proteins.fasta -b OUT
```

Or if you wish to include InterPro entry & GO mappings, you might modify this to:

```
./interproscan.sh -i test_proteins.fasta -b OUT -goterms
```

## Debugging I5

It is possible to debug I5 using IntelliJ IDEA when running it directly from the shell script in the build environment.

### Configure IntelliJ for debugging

Add a new build / run configuration.  Click on the gold + symbol on the dialogue and select "Remote".

Switch "Debugger mode" from the default "Attach" to "Listen".

### Run the debugger and interpro-debug.sh script

Run the debug confuration in IntellIJ that you set up in the previous step.  This will now listen for the JVM to start up.

Run the interproscan-debug.sh shell script.

## Obtaining / Building / Running I5 HTML output

  * If you haven't already, check out the latest build of InterProScan core from Subversion http://code.google.com/p/interproscan/source/browse/?#svn%2Ftrunk%2Fcore%253Fstate%253Dclosed
  * See [How to checkout from Subversion](http://code.google.com/p/interproscan/source/checkout)
  * cd into the core directory, where the master pom.xml file (Maven build file) is located.
  * Run `mvn clean install` to build and install (into your local Maven repository) all of the modules for I5.
  * Then cd into the web directory and run `mvn clean install jetty:run-war`
  * View the HTML output for a certain proteins matches and structural matches in a web browser, for example http://localhost:8080/proteins/P38398 or http://localhost:8080/protein-structures/P38398
