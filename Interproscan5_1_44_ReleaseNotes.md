## Release Notes

**31st October, 2013**. This release includes bug fixes only, related to certain output formats (GFF3, HTML and SVG) and performance.

This release of InterProScan 5 DOESN'T include a data update (it is still using InterPro version **44.0** data).

### What’s New

#### Fixed Issues

  * Improved InterProScan performance.
  * Fixed issues with [running InterProScan in cluster mode](https://code.google.com/p/interproscan/wiki/ClusterMode) (-mode cluster) on some cluster setups.
  * Fixed SVG,HTML output rendering issue for unintegrated signature matches with multiple locations.
  * Fixed SVG,HTML output rendering issue for 'Domains and repeats' sections.
  * The -d option now works with (or without) a trailing "/" present at the end of the directory name.


#### Known Issues
Documented on the following Wiki page [Known issues](i5_1_44_KnownIssues) or on [Google Code's Issue List](https://code.google.com/p/interproscan/issues/list).

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).
