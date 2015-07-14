## Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please [contact us](Feedback).

### Open issues in InterProScan 5.10-50.0

We are aware of the following issues, which will be fixed as soon as possible.

#### 1. Authenticated proxy servers are not supported (Issue 36 (on Google Code))

At the moment proxy servers requiring authentication are not supported.

#### 2. InterProScan 5 doesn't work with Java 8 (Issue 35 (on Google Code))

InterProScan 5 will not work using Java 1.8 (Status: Mar 6, 2014). You should use Java 1.6 or 1.7. A complete list of Java requirements for InterProScan 5 can be found on the following page:

https://code.google.com/p/interproscan/wiki/InstallationRequirements

Newer versions of Java 8 haven't been tested since March 2014.

#### 3. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

#### 4. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by switching off all unit tests:
```
mvn -Dmaven.test.skip=true clean install
```

#### 5. Zero e-values for pre-calculated PANTHER and SUPERFAMILY matches

Zero e-values for pre-calculated PANTHER and SUPERFAMILY matches in the result files (TSV,XML,GFF3).

#### 6. The match lookup service misses 0.6% of un-integrated signatures

Currently the public and the local installation of the match lookup service are missing 0.6% of un-integrated signatures (mainly un-integrated matches from PANTHER, Pfam and PRINTS). The only way to avoid that is to run all calculations locally (switch off the lookup service: -dp option).

#### 7. Pre-calculated match lookup service has the wrong evalue for PIRSF 3.01

Issue 60 (on Google Code) has been fixed in the InterProScan 5.10-50.0 release, PIRSF 3.01 evalues are now displayed correctly. However the PIRSF 3.01 evalues in the 5.9-50.0 match lookup service continue to be incorrect. This will be fixed in the next release of the lookup service, until then as a workaround you can disable the match lookup service (use the -dp option).
