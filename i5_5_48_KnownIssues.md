## Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please [contact us](Feedback).

### Open issues in InterProScan 5.5-48.0

We are aware of the following issues, which will be fixed as soon as possible.

#### 1. Missing Gene3D matches

InterProScan version 5.5-48.0 cannot get matches for Gene3D from the precalculated match lookup service. As such, if you do not disable the use of the precalculated match lookup service.(using -dp or --disable-precalc) you will not get Gene3d matches.

#### 2. Authenticated proxy servers are not supported (Issue 36 (on Google Code))

At the moment proxy servers requiring authentication are not supported.

#### 3. InterProScan 5 doesn't work with Java 8 (Issue 35 (on Google Code))

InterProScan 5 will not work using Java 1.8 (Status: Mar 6, 2014). You should use Java 1.6 or 1.7. A complete list of Java requirements for InterProScan 5 can be found on the following page:

https://code.google.com/p/interproscan/wiki/InstallationRequirements

Newer versions of Java 8 haven't been tested since March 2014.

#### 4. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

#### 5. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by running switching off the tests:
```
mvn -Dmaven.test.skip=true clean install
```

#### 6. Zero e-values for pre-calculated PANTHER and SUPERFAMILY matches

Zero e-values for pre-calculated PANTHER and SUPERFAMILY matches in the result files (TSV,XML,GFF3).
