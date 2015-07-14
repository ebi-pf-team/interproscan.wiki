## Introduction

### What is InterProScan?
[InterPro](http://www.ebi.ac.uk/interpro/) is a database which integrates together predictive information about proteins' function from a number of partner resources, giving an overview of the families that a protein belongs to and the domains and sites it contains.

Users who have novel nucleotide or protein sequences that they wish to functionally characterise can use the software package InterProScan to run the scanning algorithms from the InterPro database in an integrated way.  Sequences are submitted in FASTA format. Matches are then calculated against all of the required member database's signatures and the results are then output in a variety of formats.

### Supported Platforms

  * 32 bit Linux
  * 64 bit Linux

_There are no versions planned for Windows or Apple operating systems._

This is due to constraints in the various third-party binaries that InterProScan runs.

### New in Release Candidate 4

  * Synchronized with InterPro version 40.0
    * PIRSF - updated to version 2.82
  * Fully self-contained SVG output.
  * LSF cluster functionality (See [Appendix A](RC4_Appendix_A_LSF))

### Coming soon, in the next release (RC5 - February 2013)
To coincide with the release of InterPro 41.0.
  * Sun Grid Engine / Oracle Grid Engine integration (planned)

### How is InterProScan 5 different to InterProScan 4?
InterProScan 5  differs from [InterProScan v4.x](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/index.html) in the following ways:

  * New analysis type: [Phobius](http://phobius.sbc.su.se/) for transmembrane and signal peptide prediction
  * New feature: ability to map InterPro results back to the original nucleotide sequences that were submitted
  * New feature: option to look up biological pathways that the protein is potentially involved in
  * New output formats: "IMPACT" XML format and GFF3.0
  * Improved graphical (HTML and SVG) representations of the protein matches

#### LSF Cluster users

This release candidate includes new functionality to allow components of the analysis to be farmed out on an LSF cluster.
Full details of this can be found in [Appendix A](RC4_Appendix_A_LSF)
