## Release Notes

**3rd November 2016**. We are pleased to announce the release of InterProScan 5 (**version 5.21-60.0**).

This release of InterProScan 5 includes a data update (using InterPro version **60.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 60.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * New member database MobiDB lite (1.0).
  * Integration of 107 new methods from the CDD (101) and PANTHER (6) databases.

#### Other updates
  *  Residue annotation information is now available from the CDD and SFLD databases, which is displayed in the XML and HTML [output formats](https://github.com/ebi-pf-team/interproscan/wiki/OutputFormats) where available. This feature is enabled by default, see also the latest [usage instructions](HowToRun). If you parse InterProScan XML output files then your parsers may need to be changed. 

#### Fixed issues
  *  Re-built the SFLD binaries supplied by default with InterProScan such that they now also work on Red Hat Linux 6.x.
  *  InterProScan does not block if the user home directory is not defined.

#### Known Issues
Documented on the following Wiki page [Known issues](KnownIssues).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).