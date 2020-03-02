## Release Notes

**23rd January 2020**. We are pleased to announce the release of InterProScan 5 (**version 5.40-77.0**).

This release of InterProScan 5 includes a data update (using InterPro version **77.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 77.0](http://www.ebi.ac.uk/interpro/release_notes.html).

#### Software updates
  * InterProScan now requires Java 11

#### Bug fixes
  * Fixed bug that prevented analysing nucleotide sequences 

# Known issues in this version

## Open issues in InterProScan

We are aware of the following issues, which will be fixed as soon as possible:

### 1. Authenticated proxy servers are not supported.

At the moment proxy servers requiring authentication are not supported.

### 2. FingerPRINTScan errors on older systems.

On older linux systems, you may get FingerPRINTScan run errors. To solve this you should follow the instructions on https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#fingerprintscan

### 3.  Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

### 4. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by switching off all unit tests:

```
mvn -Dmaven.test.skip=true clean install
```