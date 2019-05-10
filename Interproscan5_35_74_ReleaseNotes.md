## Release Notes

**9th May 2019**. We are pleased to announce the release of InterProScan 5 (**version 5.35-74.0**).

This release of InterProScan 5 includes a data update (using InterPro version **74.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 74.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * The addition of 156 InterPro entries.
  * Integration of 174 new methods from the CATH-Gene3D (100), CDD (28) and PANTHER (46) databases.
  * Deprecation of the ProDom (2006.1) database. 

#### Software Changes
  * By default InterProScan will continue to run all configured analyses. A new "-exclappl" or "--excl-applications" command line option allows you to specify a list of analyses you **do not** want InterProScan to run (providing an alternative to the existing "-appl" or "--applications" option which specifies those you **do** want to run).
  * The ProDom analysis has been deprecated and is no longer ran by default. However, the deprecated analysis can still be included if required, for example by using the "-incldepappl ProDom" or "--incl-dep-applications ProDom" command line option.

#### Known Issues
Documented on the following Wiki page [Known issues](KnownIssues).

#### Reporting Issues
Did you find a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).