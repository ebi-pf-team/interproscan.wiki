## Release Notes

**2nd April 2015**. We are pleased to announce the release of InterProScan 5 (**version 5.11-51.0**).

This release of InterProScan 5 includes a data update (using InterPro version **51.0** data) and minor software updates listed below.

### What’s New

#### Data update
  * Synchronized with [InterPro version 51.0](http://www.ebi.ac.uk/interpro/release_notes.html)
    * An update to TIGRFAMs (15.0), HAMAP (201502.04)
    * Integration of 315 new methods from the CATH-Gene3D, HAMAP, PANTHER, PIRSF, Pfam, ProDom, SUPERFAMILY and TIGRFAMs databases
  * The latest HAMAP 201502.04 analysis features improved performance over the previous version, and has a new dependency on Python 2.7.x (see full [InterProScan installation requirements](https://code.google.com/p/interproscan/wiki/InstallationRequirements)).
  * To reduce redundancy, the UniProt Knowledgebase (UniProtKB) team has removed sequences corresponding to highly redundant bacterial proteomes. This has resulted in 50% decrease in the number of proteins matched by InterPro 51.0. For more information, please refer to http://www.uniprot.org/.

#### Fixed issues
  * Issue 60 (on Google Code): PIRSF HMMER3 raw match parser is storing the wrong evalue
  * Issue 61 (on Google Code): The match lookup service misses 0.6% of un-integrated signatures

#### Known Issues
Documented on the following Wiki page [Known issues](i5_11_51_KnownIssues) or on [Google Code's Issue List](https://code.google.com/p/interproscan/issues/list).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).
