# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan 5.20-59.0

We are aware of the following issues, which will be fixed as soon as possible:

### 1. SFLD binary errors on Redhat 6.x.
On older linux systems, you may get SFLD run errors. To solve this you should copy the files in 
 ftp://ftp.ebi.ac.uk/pub/databases/interpro/iprscan/5/bin/sfld_binary.zip into bin/sfld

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