## Introduction

### What is InterProScan?
[InterPro](http://www.ebi.ac.uk/interpro/) is a database which integrates together predictive information about proteins' function from a number of partner resources, giving an overview of the families that a protein belongs to and the domains and sites it contains.

Users who have novel nucleotide or protein sequences that they wish to functionally characterise can use the software package InterProScan to run the scanning algorithms from the InterPro database in an integrated way.  Sequences are submitted in FASTA format. Matches are then calculated against all of the required member database's signatures and the results are then output in a variety of formats.

### Supported Platforms

  * 32 bit Linux
  * 64 bit Linux

_There are no versions planned for_ **Windows** or **Apple (MAC OS X)** _operating systems._

This is due to constraints in the various third-party binaries that InterProScan runs.

### New in Release Candidate 6

  * Synchronized with InterPro version 42.0
  * TIGRFAM - updated to version 13.0
  * HAMAP - updated to version 201302.26

#### New features
  * SGE cluster mode configuration now [available ](InterProScan5ClusterMode)
  * Proxy set up for the lookup service now available (within the interproscan.properties file)
  * HMMER3 and HMMER2 are configurable now (within the interproscan.properties file)
  * Get SVG output unarchived (simple set 'archiveSVGOutput' within the interproscan.properties file to false)
  * InterProScan5 now checks if it is synchronised with the precalculated match lookup service

#### Changes

  * TSV and GFF output now writes results for accessions with the same sequence on multiple lines.
  * TSV and GFF output now orders GO ids and pathways consistently

#### Bug fixes

  * Issue 8 (on Google Code) - Relative/absolute path issue for the following options (-i),(-b),(-o),(-T)
  * All IUPAC characters for nucleotide sequences are now accepted
  * All analysis which are not in the lookup service (Coils, SignalP,TMHMM, Phobius) will run locally
  * If the precalculated match lookup service fails, InterProScan continues to run locally

### How is InterProScan 5 different to InterProScan 4?
InterProScan 5  differs from [InterProScan v4.x](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/index.html) in the following ways:

  * New analysis type: [Phobius](http://phobius.sbc.su.se/) for transmembrane and signal peptide prediction
  * New feature: ability to map InterPro results back to the original nucleotide sequences that were submitted
  * New feature: option to look up biological pathways that the protein is potentially involved in
  * New output formats: "IMPACT" XML format and GFF3.0
  * Improved graphical (HTML and SVG) representations of the protein matches

#### LSF Cluster users

Interproscan 5 allows components of the analysis to be farmed out on an LSF or SGE cluster.
Full details of this can be found in [Running in Cluster Mode](InterProScan5ClusterMode)
