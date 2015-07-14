## Obtaining a copy of InterProScan 5

Create a directory, enter it and retrieve the compressed distribution.

There are two compressed files that you will need to download - the core InterProScan 5 distribution and (optionally) the separate model files for the Panther member database.

### Obtaining the core InterProScan software

The compressed distribution is approximately 3.2GB and expands to approximately 10GB.

Note that the 32 bit distribution will not work on 64 bit Linux and vice versa.

#### 32 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-32-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-32-bit.tar.gz5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC4-32-bit.tar.gz5
# Must return *interproscan-5-RC4-32-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```



(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-32-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-32-bit.tar.gz))

#### 64 bit distribution
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-64-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-64-bit.tar.gz5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5-RC4-64-bit.tar.gz5
# Must return *interproscan-5-RC4-64-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```

(Direct link: [ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-64-bit.tar.gz](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5RC4/interproscan-5-RC4-64-bit.tar.gz))

As the compressed file is very large, it is **strongly recommended** that you use md5sum to check that the file has been downloaded without errors, as described above.

Extract the tar ball:

```
tar -pxvzf interproscan-5-RC4-*-bit.tar.gz

# where:
#     p = preserve the file permissions
#     x = extract files from an archive
#     v = verbosely list the files processed
#     z = filter the archive through gzip
#     f = use archive file
```

This is a completely self-contained version that includes member database specific binaries and model / signature files.  This should run 'out of the box' on a Linux system.  Note that it excludes Panther (which can be downloaded separately - see below) and analyses that contain components for which you are obliged to acquire your own license.

### Installing Panther Models

InterProScan 5 includes the [Panther member database analysis](http://www.pantherdb.org/).

  * RC4 includes the **same version of Panther as RC2 and RC3**, so you can avoid re-downloading if you already have this version.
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
