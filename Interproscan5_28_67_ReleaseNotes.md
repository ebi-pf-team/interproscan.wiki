## Release Notes

**1st March 2018**. We are pleased to announce the release of InterProScan 5 (**version 5.28-67.0**).

This release of InterProScan 5 includes a data update (using InterPro version **67.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 67.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * The addition of 1139 InterPro entries.
  * An update to CATH-Gene3D (4.2.0)
  * Integration of 1362 new methods from the CATH-Gene3D (853), CDD (238), SUPERFAMILY (47), PANTHER (217), Pfam (3) and SFLD (4) databases.

#### New Features
  * HMM length and HMM bounds are now populated for all HMMER based analyses where possible
  * Rather than including all models assigned to a signature (e.g. for CATH-Gene3D and SUPERFAMILY) InterProScan will now only include the model responsible for the match
  * These changes will result in a slight change of JSON and XML output format http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5
  * Improvements in nucleotide sequence search, a new "binary.getorf.parser.filtersize=12" setting in the interproscan.properties file will instruct InterProScan to only process the x longest ORFs for each nucleotide sequence (resulting in improved performance)

#### Bug Fixes
  * Nucleotide sequence search: InterProScan no longer hangs for nucleotide sequence inputs 

#### Known Issues
Documented on the following Wiki page [Known issues](KnownIssues).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).