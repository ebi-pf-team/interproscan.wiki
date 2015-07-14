## Installation Requirements

Note that InterProScan and the individual member database analyses are  processor and memory intensive.

A minimum recommended specification is 2 cores and 4 GB of RAM, which will allow the analysis of perhaps 5 - 10 sequences at one go.

Software requirements:

  * Linux, 32 bit or 64 bit (64 bit recommended).
  * Perl (default on most Linux distributions)
  * The **Oracle / Sun** Java 6 JVM
  * Environment variables set
    * JAVA\_HOME should point to the location of the JVM
    * $JAVA\_HOME/bin should be added to the CLASSPATH

#### Which version of Linux am I running?

To determine if you have a 32 bit or a 64 bit distribution, enter on the command line:

```
uname -a
```

The exact response will depend upon the hardware vendor & architecture, however typical responses may look like:

**64 Bit** as hinted by x86\_64
```
$ uname -a
Linux bob.com 2.6.11-1.27_FC3 #1 Tue May 17 20:24:57 EDT 2011 x86_64 x86_64 x86_64 GNU/Linux
```

**64 Bit** as hinted by ia64
```
$ uname -a
Linux fred.com 2.6.9-5.0.5.EL #1 SMP Fri Apr 8 14:20:58 EDT 2011 ia64 ia64 ia64 GNU/Linux
```

**32 Bit** as hinted by i686
```
$ uname -a
Linux jim.com 2.6.10-1.771_FC2smp #1 SMP Mon Mar 28 01:10:51 EST 2011 i686 i686 i386 GNU/Linux
```

If you are still in any doubt, ask your systems administrator.

#### Testing the Java Environment

To test your environment, enter on the command line

```
java -version
```

This should report a version of java is available, similar to:

```
java version "1.6.0_20"
Java(TM) SE Runtime Environment (build 1.6.0_20-b02)
Java HotSpot(TM) Server VM (build 16.3-b01, mixed mode)
```

**The version number should starts with 1.6.** The third line should include "Java HotSpot (TM)"

_InterProScan 5 will probably work with Java 1.7+.  We have not tested this yet however and cannot support installations using this version of Java._

InterProScan 5 will also work if the version information reports the OpenJDK JVM,  though we have not extensively tested on OpenJDK. If InterProScan 5 fails to run on OpenJDK, you can  obtain and install the Oracle / Sun JVM. (See http://www.oracle.com/technetwork/java/javase/downloads/index.html).

To test that Perl is installed, enter on the command line

```
perl -version
```

This should report a version of Perl is available, similar to:

```
This is perl, v5.10.1 (*) built for i486-linux-gnu-thread-multi

Copyright 1987-2009, Larry Wall

...etc
```

A default Perl installation is sufficient: no third party Perl modules need to be installed.
