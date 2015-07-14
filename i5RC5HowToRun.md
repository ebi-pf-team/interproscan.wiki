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

A list of all available analyses is in the section "[Included Analyses](#Included_Analyses)"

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
Please see [Appendix A](RC5_Appendix_A_LSF)
