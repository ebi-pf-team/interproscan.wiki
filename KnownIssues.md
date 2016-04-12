# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan 5.17-56.0

We are aware of the following issues, which will be fixed as soon as possible:

### 1. Authenticated proxy servers are not supported.

At the moment proxy servers requiring authentication are not supported.

###2.  Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

###3. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by switching off all unit tests:

```
mvn -Dmaven.test.skip=true clean install
```

###4.  Cluster mode problems on SGE/SLURM

The cluster mode (-mode cluster) on some SGE/SLURM clusters is nor working.
