## Obtaining a copy of InterProScan 5

To have a complete install of the InterProScan 5 software you need to complete the following 3 steps:

  1. [Install the core InterProScan software](i5RC5HowToObtainingACopy#1._Obtaining_the_core_InterProScan_software)
  1. [Install Panther Models](i5RC5HowToObtainingACopy#2._Installing_Panther_Models)
  1. [Install/configure the  Pre-calculated Match Lookup Service](i5RC5HowToObtainingACopy#3._Using_the_Pre-calculated_Match_Lookup_Service)

### 1. Obtaining the core InterProScan software

The compressed distribution is approximately 3.2GB and expands to approximately 10GB.

Note that the 32 bit distribution will not work on 64 bit Linux and vice versa.

#### 32 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC5-32-bit.tar.gz5
# Must return *interproscan-5-RC5-32-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```



(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-32-bit.tar.gz))

#### 64 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC5-64-bit.tar.gz5
# Must return *interproscan-5-RC5-64-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC5/interproscan-5-RC5-64-bit.tar.gz))

As the compressed file is very large, it is **strongly recommended** that you use md5sum to check that the file has been downloaded without errors, as described above.

Extract the tar ball:

```
tar -pxvzf interproscan-5-RC5-*-bit.tar.gz

# where:
#     p = preserve the file permissions
#     x = extract files from an archive
#     v = verbosely list the files processed
#     z = filter the archive through gzip
#     f = use archive file
```

This is a completely self-contained version that includes member database specific binaries and model / signature files.  This should run 'out of the box' on a Linux system.  Note that it excludes Panther (which can be downloaded separately - see below) and analyses that contain components for which you are obliged to acquire your own license.

### 2. Installing Panther Models

InterProScan 5 includes the [Panther member database analysis](http://www.pantherdb.org/).

  * RC5 includes the **same version of Panther as RC2, RC3 and RC4**, so you can avoid re-downloading if you already have this version.
  * If you are upgrading from RC1 you **must** download and install this version to include Panther analyses.

#### Before Installing Panther Data

First ensure you have extracted the appropriate 32-bit or 64-bit distribution of InterProScan 5

The path where this is extracted will be referred to below as `[InterProScan5 home]`.


#### Download the Panther model data

Download the latest Panther data files from the FTP site into the `[InterProScan5 home]/data/` directory:

```
cd [InterProScan5 home]/data/

wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/data/panther-data-7.2.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/data/panther-data-7.2.tar.gz5
```

This is a very large file, (approximately 4.6 GB) so it is **strongly recommended** that you check the MD5 checksum on the file after you have downloaded it:

```
md5sum -c panther-data-7.2.tar.gz5
# This must return *panther-data-7.2.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

#### Install Panther Data

Extract the Panther data files to the required location, e.g.

```
cd [InterProScan5 home]/data

tar -pxvzf panther-data-7.2.tar.gz
```

#### OPTIONAL: Installing Panther in a different location

You may wish to install the Panther data files in a different location on the file system.  If you do this, you will need to edit the
`[InterProScan5 home]/interproscan.properties` file and set the following
property to point to the correct location:

```
panther.models.dir.7.2=PATH_TO/panther/7.2/model
```

### 3. Using the Pre-calculated Match Lookup Service

The pre-calculated match lookup web service is able to provide matches to more than 30 million protein sequences, including all of the sequence in UniProtKB. InterProScan 5 uses this service to retrieve pre-calculated matches, reducing the need for compute on your server and speeding up the response time.

As this is a web service, your servers will need to have external access to http://www.ebi.ac.uk to use it.

If you are behind a firewall that prevents such access and you are unable to configure access, you could
  * **either** [download and install the InterProScan 5 lookup service](i5RC5LocalLookupService) locally
  * **or** turn off the use of this service, which means the analysis will run locally without any match lookup
> > To turn off the use of the service, either use the -dp command line option or edit **interproscan.properties** and add a # to the start of the following line to comment out the line or delete the following line, near the bottom of the file:
```
precalculated.match.lookup.service.url=http://www.ebi.ac.uk/interpro/match-lookup
```

It is important to note that the running version of the Pre-calculated match lookup service will be synchronized with the currently available version of InterProScan 5.
