## Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please [contact us](Feedback).

### Open issues in InterProScan 5.1-44.0

We are aware of the following issues, which will be fixed as soon as possible.

#### 1. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

#### 2. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by running switching off the tests:
```
mvn -Dmaven.test.skip=true clean install
```
