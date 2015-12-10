# Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please contact us.

## Open issues in InterProScan 5.15-54.0

We are aware of the following issues, which will be fixed as soon as possible:

### 1. Authenticated proxy servers are not supported.

At the moment proxy servers requiring authentication are not supported.

###2. InterProScan 5 doesn't work with Java 8.

InterProScan 5 will not work using Java 1.8. You should use Java 1.7. A complete list of Java requirements for InterProScan 5 can be found on the following page:

https://github.com/ebi-pf-team/interproscan/wiki/InstallationRequirements

###3. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

###4. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by switching off all unit tests:

```
mvn -Dmaven.test.skip=true clean install
```

###5. Problems deleting temp directories in distributed master mode

InterProScan can experience problems removing the temporary directories when running in "distributed_master" mode. Although an exception is thrown, the InterProScan analysis should have completed so the results will still be available.