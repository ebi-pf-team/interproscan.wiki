## Release Notes

**23rd July 2015**. We are pleased to announce the release of InterProScan 5 (**version 5.14-53.0**).

This release of InterProScan 5 includes a data update (using InterPro version **53.0** data).

### What’s New

#### Data update
  * Synchronized with [InterPro version 53.0](http://www.ebi.ac.uk/interpro/release_notes.html)
  * An update to Pfam (28.0)
  * Integration of 166 new methods from the CATH-Gene3D (3), Pfam (3), SUPERFAMILY (7) and PANTHER (153) databases.

#### New features
  * It is now possible to run InterProScan using a different configuration from the default interproscan.properties file. For more information, please refer to [HowToRun#Optional\_Configuration](HowToRun#Optional_Configuration.md).

#### Fixed issues
  * Issue 64 (on Google Code) - Existing files already in the specified InterProScan temporary directory are no longer removed (only files and directories created by InterProScan are deleted by the application).
  * Fixed an issue in which the coils results would occasionally report a match stop position that was larger than the length of the sequence.

#### Known Issues
Documented on the following Wiki page [Known issues](i5_14_53_KnownIssues.md) or on [Google Code's Issue List](https://code.google.com/p/interproscan/issues/list).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).