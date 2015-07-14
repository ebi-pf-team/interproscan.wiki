## Release Notes

**20th November 2014**. We are pleased to announce the release of InterProScan 5 (**version 5.8-49.0**).

This release of InterProScan 5 includes a data update (using InterPro version **49.0** data) and minor software updates listed below.

### What’s New

#### Data update
  * Synchronized with [InterPro version 49.0](http://www.ebi.ac.uk/interpro/release_notes.html)
    * An update to PROSITE patterns (20.105), PROSITE profiles (20.105)
    * Integration of 817 new methods from the PANTHER, PROSITE profiles, Pfam and SUPERFAMILY databases.

#### Fixed issues
  * Issue 46 (on Google Code): The attribute temporary.file.directory was ignored by distributed workers
  * Issue 55 (on Google Code): The E-value is missing in the score column of the GFF3 output format.
  * Issue 56 (on Google Code): Generation of the RAW output format does not work in CONVERT mode.

#### Known Issues
Documented on the following Wiki page [Known issues](i5_8_49_KnownIssues) or on [Google Code's Issue List](https://code.google.com/p/interproscan/issues/list).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).
