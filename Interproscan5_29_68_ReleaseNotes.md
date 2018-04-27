## Release Notes

**26th April 2018**. We are pleased to announce the release of InterProScan 5 (**version 5.29-68.0**).

This release of InterProScan 5 includes a data update (using InterPro version **68.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 68.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * The addition of 240 InterPro entries.
  * An update to HAMAP (2018_03), PROSITE patterns (2018_02) and PROSITE profiles (2018_02).
  * Integration of 381 new methods from the CATH-Gene3D (2), CDD (17), HAMAP (29), PANTHER (298), Pfam (16), ProDom (1), PROSITE profiles (16) and SUPERFAMILY (2) databases.

#### New Features

  * The previous 5.28-67.0 release saw the XML and JSON InterProScan output format updated to only include the model responsible for the match (rather than including all models assigned to a signature). In 5.29-68.0, this model information is now also included in the HTML and JSON output.
  * The supplied interproscan.properties configuration file has been simplified (with any unused or redundant properties removed).

#### Known Issues
Documented on the following Wiki page [Known issues](KnownIssues).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).