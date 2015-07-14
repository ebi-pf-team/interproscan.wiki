## Release Notes

**21st July, 2014**. We are pleased to announce the release of InterProScan 5 (**version 5.5-48.0**).

This release of InterProScan 5 includes a data update (using InterPro version **48.0** data) and minor software updates listed below.

### What’s New

#### Data update
  * Synchronized with [InterPro version 48.0](http://www.ebi.ac.uk/interpro/release_notes.html)
    * Integration of 294 new methods from the CATH-Gene3D, PANTHER, Pfam, ProDom and SUPERFAMILY databases.

#### Fixed issues
  * Improved input file/output directory validation. InterProScan 5 no longer throws an error if you do not have write permission to the input directory but are not actually trying to write any output there.

#### Other changes
  * Upgraded from HMMER3.0b2 to HMMER3.1b1, for improved speed performance of the CATH-Gene3D, Pfam, SuperFamily and TIGRFAM analyses.

#### Known Issues
Documented on the following Wiki page [Known issues](i5_5_48_KnownIssues) or on [Google Code's Issue List](https://code.google.com/p/interproscan/issues/list).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).
