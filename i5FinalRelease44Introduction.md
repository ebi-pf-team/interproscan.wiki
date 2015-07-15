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

  * ...
  * ...


#### Release notes:
  * [Galaxy](http://galaxyproject.org/) wrapper available now [here](https://github.com/bgruening/galaxytools/tree/master/iprscan5)


#### Changes
  * If the match lookup service version is different from the locally-installed InterProScan 5 version the program will no longer exit. Instead it will display a warning and continue to run the calculations locally

#### Bug fixes
  * Non-standard fasta headers in nucleotide sequences no no longer cause InterProScan 5 to crash. As an interrim solution the full header line has all spaces converted to underscores and is used as the identifier.
  * Url-unfriendly characters in sequence headers (eg '/') are converted to underscores when used as filenames for html and svg output
  * Nucleotide mode no longer crashes if there are no predicted protein sequences generwated by getorf
  * Sequence header line parsing now copes better with non-standard formats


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