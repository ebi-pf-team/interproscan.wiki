## Release Notes

**11th May 2017**. We are pleased to announce the release of InterProScan 5 (**version 5.24-63.0**).

This release of InterProScan 5 includes a data update (using InterPro version **63.0** data).

### What’s New

#### Data Update
  * Synchronized with [InterPro version 63.0](http://www.ebi.ac.uk/interpro/release_notes.html).
  * An update to Pfam (v. 31.0) and to the PIRSF post-processing algorithm.
  * Integration of 385 new methods from the CDD (188), Pfam (5), SUPERFAMILY (17), PANTHER (149), CATH-Gene3D (25) and SMART (1) databases.  

# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan 5 (**version 5.24-63.0**)

We are aware of the following issues, which will be fixed as soon as possible:

### 1. CDD/RPSBlast, Gene3D and SFLD errors on older systems.

On older linux systems, you may get rpsblas or sfld_postprocess errors like 
``` /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.15' not found (required by bin/...) ```

We have binaries that run on older linux systems such as redhat 6.x. 
 * For SFLD errors, copy the files in ftp://ftp.ebi.ac.uk/pub/databases/interpro/iprscan/5/bin/rh6/sfld_binary.zip into bin/sfld/
 * For Gene3D copy the following binary (https://github.com/UCLOrengoGroup/cath-tools/releases/download/v0.12.26/cath-resolve-hits.centos6) into bin/gene3d/4.1.0/ and rename it to bin/gene3d/4.1.0/cath-resolve-hits. Further add the following to the interproscan.properties file :
cath.resolve.hits.switches.gene3d=--input-format=hmmer_domtblout
 * For CDD/rpsblast errors,  copy the files in ftp://ftp.ebi.ac.uk/pub/databases/interpro/iprscan/5/bin/rh6/rpsblast_binary.zip into bin/blast/ncbi-blast-2.3.0+/ or else you should follow the instructions on how to compile rpsblast/rpsbproc as found here: ftp://ftp.ncbi.nih.gov/pub/mmdb/cdd/rpsbproc/README

 If you continue to get errors, send us a message http://www.ebi.ac.uk/support/interpro-general-query 
or compile the relevant binaries for your system by following the instruction https://github.com/ebi-pf-team/interproscan/wiki/CompilingBinaries#rpsblastrpsbproc
 

#### Reporting Issues
You found a bug? Or do you want to give us your feedback? Please use [EMBL EBI's support form](http://www.ebi.ac.uk/support/interproscan).