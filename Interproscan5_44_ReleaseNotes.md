## Release Notes

**26 September, 2013**. We are delighted to announce the _**official release**_ of InterProScan 5 (**version 5-44.0**), which completely replaces version 4.8. InterProscan 4.8 is now retired, and will receive no more data updates, although it will still be available for download for a time. You will find more information on how to migrate from v4 to v5 [here](MigratingInterProScanVersions).

This release of InterProScan 5 includes a data update (using InterPro version **44.0** data) and bug fixes related to stability, convert mode and nucleic acid sequence analysis.

### What’s New

#### Data update
  * Synchronized with [InterPro version 44.0](http://www.ebi.ac.uk/interpro/release_notes.html)
    * PANTHER - updated to version 8.1
    * PIRSF - updated to version 2.84

#### Fixed Issues

  * Non-standard FASTA seq headers no longer cause nucleotide mode to crash (Issue 13 (on Google Code))
  * The temporary.file.directory in the interproscan.properties is now the default temporary directory location
  * If the precalculated match lookup service fails (e.g. if unavailble or out of sync, because of a version update), InterProScan continues to run locally
  * In the distributed mode, InterProScan 5 workers now exit immediately at the end of their lifespan
  * Convert mode no longer misbehaves for nucleic acid sequences (Issue 29 (on Google Code))
  * Fixed SVG rendering problem


#### Miscellaneous
  * [Galaxy](http://galaxyproject.org/) wrapper available now [here](https://github.com/bgruening/galaxytools/tree/master/iprscan5)
  * New documentation page on [how to migrate from InterProScan v4 to v5](MigratingInterProScanVersions)


#### Known Issues
Documented on the following Wiki page [Known issues](i5_44_KnownIssues) or on [Google Code's Issue List](https://code.google.com/p/interproscan/issues/list).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).
