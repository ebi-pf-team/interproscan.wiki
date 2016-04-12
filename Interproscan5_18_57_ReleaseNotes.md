## Release Notes

**14th April 2016**. We are pleased to announce the release of InterProScan 5 (**version 5.18-57.0**).

This release of InterProScan 5 includes a data update (using InterPro version **57.0** data).

### What’s New

#### Data update
  * Synchronized with [InterPro version 57.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * An update to Pfam (29.0), SMART profiles (7.1).
  * Integration of 639 new methods from the Pfam (80), SUPERFAMILY (11), ProDom (6), SMART (279) and PANTHER (263) databases.

#### Other updates
  * A minor update to fingerPRINTScan binary (used for PRINTS analysis) such that it works out of the box on a wider range of modern linux systems.
  * Improved performance when analysing large input sets particularly in the default (standalone) mode.

#### Fixed issues
  *  Fixed issues encountered when running InterProScan in cluster mode (--mode cluster) on SGE/SLURM, where in certain scenarios InterProScan would run forever.

#### Known Issues
Documented on the following Wiki page [Known issues](KnownIssues).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).