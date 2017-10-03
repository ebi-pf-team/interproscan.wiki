## Release Notes

**6th July 2017**. We are pleased to announce the release of InterProScan 5 (**version 5.25-64.0**).

This release of InterProScan 5 includes a data update (using InterPro version **64.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 64.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * The addition of 658 new InterPro entries.
  * An update to CDD (v. 3.16).
  * Integration of 1259 new methods from the CDD (460), Pfam (436), SUPERFAMILY (4), PANTHER (146), CATH-Gene3D (19), PIRSF (17) and ProDom (177) databases.  

#### Known Issues

# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan

We are aware of the following issues, which will be fixed as soon as possible:

### 1. CDD/RPSBlast, Gene3D and SFLD errors on older systems.

On older linux systems, you may get rpsblas or sfld_postprocess errors like 
``` /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.15' not found (required by bin/...) ```

There are SFLD, Gene3D binaries that run on older linux systems such as redhat 6.x. For CDD/RPSBlast you will have to compile the sources. 
* For SFLD errors, copy the files in ftp://ftp.ebi.ac.uk/pub/databases/interpro/iprscan/5/bin/rh6/sfld_binary.zip into bin/sfld/
 * For Gene3D copy the following binary (https://github.com/UCLOrengoGroup/cath-tools/releases/download/v0.12.26/cath-resolve-hits.centos6) into bin/gene3d/4.1.0/ and rename it to bin/gene3d/4.1.0/cath-resolve-hits. Further add the following to the interproscan.properties file :
cath.resolve.hits.switches.gene3d=--input-format=hmmer_domtblout
 * For CDD/rpsblast errors, you should follow the instructions on how to compile rpsblast/rpsbproc as found here: https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#cdds-rpsblastrpsbproc

 If you continue to get errors, send us a message http://www.ebi.ac.uk/support/interpro-general-query 
or compile the relevant binaries for your system by following the instruction https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#cdds-rpsblastrpsbproc
 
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
