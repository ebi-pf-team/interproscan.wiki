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
# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan

We are aware of the following issues, which will be fixed as soon as possible:

### 1. CDD/RPSBlast errors on older or new systems.

On older linux systems or latest releases, you may get rpsblast errors like 
``` /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.15' not found (required by bin/...) ```

For CDD/RPSBlast you will have two choices:
 * download the ncbi-blast-2.6.0+ tarball from NCBI and  extract rpsblast and copy to bin/blast/ncbi-blast-2.6.0+/   OR
 * follow the instructions on how to compile rpsblast/rpsbproc as found here: https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#cdds-rpsblastrpsbproc

If you continue to get errors even after compiling the necessary binaries for your system as documented in https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries send us a message http://www.ebi.ac.uk/support/interpro-general-query 
 
### 2. Authenticated proxy servers are not supported.

At the moment proxy servers requiring authentication are not supported.

### 3. FingerPRINTScan errors on older systems.

On older linux systems, you may get FingerPRINTScan run errors. To solve this you should follow the instructions on https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#fingerprintscan

### 4.  Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

### 5. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by switching off all unit tests:

```
mvn -Dmaven.test.skip=true clean install
```

#### Reporting Issues
Did you find a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).