## Known issues

This page documents the latest list of known issues to be aware of. For assistance with other InterProScan problems, please [contact us](Feedback).

### Open issues in InterProScan 5.2-45.0

We are aware of the following issues, which will be fixed as soon as possible.

#### 1. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

#### 2. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan. This can be avoided by running switching off the tests:
```
mvn -Dmaven.test.skip=true clean install
```

#### 3. Hanging master under certain circumstances in CLUSTER mode
Under certain circumstances it is possible that InterProScan is hanging. This will only happen in CLUSTER mode. You will notice on the farm that the master application is running meanwhile all workers had shut down.

One way to avoid the happening of such circumstances is to increase the time of the following parameter in your properties file:
**jvm.maximum.idle.time.seconds**=300
