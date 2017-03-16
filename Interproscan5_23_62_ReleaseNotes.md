## Release Notes

**16th March 2017**. We are pleased to announce the release of InterProScan 5 (**version 5.23-62.0**).

This release of InterProScan 5 includes a data update (using InterPro version **62.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 62.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * An update to GENE3D (4.1.0), PROSITE patterns (20.132), HAMAP (201701.18) and PROSITE profiles (20.132). 
  * Integration of 527 new methods from the CDD (133), Pfam (3), SUPERFAMILY (46), PROSITE profiles (36), PANTHER (139), CATH-Gene3D (23), HAMAP (81), SFLD (64) and ProDom (2) databases.  

#### New features
  * A new JSON format has been added to the list of InterProScan's available [output formats](OutputFormats). This format is an alternative to the XML output and is not enabled by default. To obtain JSON output simply include the "json" option in your list of requested formats, for example "-f json". 
  * To display the version number of the InterProScan software you are running you can use the new input option "-version" or "--version". For example, "./interproscan.sh -version".

#### Known Issues
Documented on the following Wiki page [Known issues](KnownIssues).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).