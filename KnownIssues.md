# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan

We are aware of the following issues, which will be fixed as soon as possible:

### 1. CDD/RPSBlast, Gene3D  errors on older or new systems.

On older linux systems or latest releases, you may get rpsblast or sfld_postprocess errors like 
``` /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.15' not found (required by bin/...) ```

There are Gene3D binaries that run on older linux systems such as redhat 6.x. For CDD/RPSBlast you will have to compile the sources. 
 * For Gene3D, download cath-resolve-hits v0.15.2  that corresponds to your system from the following page https://github.com/UCLOrengoGroup/cath-tools/releases/tag/v0.15.2 into bin/gene3d/4.2.0/ and rename it to bin/gene3d/4.2.0/cath-resolve-hits. 
 * For CDD/rpsblast errors, you should follow the instructions on how to compile rpsblast/rpsbproc as found here: https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#cdds-rpsblastrpsbproc

If you continue to get errors you can try compiling the necessary binaries for your system as documented in https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries or send us a message http://www.ebi.ac.uk/support/interpro-general-query 
 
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