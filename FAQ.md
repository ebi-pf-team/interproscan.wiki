# InterProScan 5 - Frequently Asked Questions

  * InterProScan 5 FAQ
    * How can I subscribe for the mailing list to get updates?
    * Did you know that InterPro has a twitter account?
    * What should I do if one of the binaries included with InterProScan 5 doesn't work on my system?
    * Where can I find the XSD of the XML output?
    * How can I migrate from InterProScan 4 to InterProScan 5?
    * Which cluster does InterProScan 5 support?
    * Why does InterProScan 5 use blastall 2.2.6 and 2.2.19?
    * Did you know that [Galaxy](http://galaxyproject.org/) has a wrapper for InterProScan 5?
    * I get Java errors on running InterProScan 5
    * How to analyse a huge amount of protein sequences (>3000)?

### 1.How can I subscribe for the mailing list to get updates?

Like announcements of new releases etc.
Please subscribe to the following mailing list:
[interproscan-announce mailing list](http://listserver.ebi.ac.uk/mailman/listinfo/interproscan-announce)


### 2.Did you know that InterPro has a twitter account?

We use it to announce InterProScan releases, data updates and other items that we think would be of interest to InterPro's users.

Follow us on Twitter: [@InterProDB](https://twitter.com/InterProDB)


### 3.What should I do if one of the binaries included with InterProScan 5 doesn't work on my system?

First check that you have the correct distribution for your system (32-bit or 64-bit).

Please note that for some binaries (e.g. blastall and coils) only pre-compiled 32-bit binaries are available, so the 64-bit distribution contains these. This may or may not cause a problem on your system, but if you are using 64-bit Ubuntu you can try this (to enable you to run 32-bit binaries on a 64-bit system):

```
sudo apt-get install ia32-libs-multiarch
...or...
sudo apt-get install ia32-libs
```

If you are still having problems, please see the section [Compiling binaries](CompilingBinaries) for instructions on how to compile the various binaries on your own system.

### 4.Where can I find the XSD of the XML output?

The XML Schema Definition (XSD) is linked under the [Extensible Markup Language (XML)](http://code.google.com/p/interproscan/wiki/InterProScan5OutputFormats) section.

### 5.How can I migrate from InterProScan 4 to InterProScan 5?

We created a Wiki page to describe the important changes between v4.x and v5 that will need to be taken into account. You will find it [here](MigratingInterProScanVersions).

### 6.Which cluster does InterProScan 5 support?

In theory InterProScan 5 is written flexible enough to run on any cluster platform and not only on LSF and SGE. But LSF and SGE are the only platforms we can test here at the EBI. We had feedback from users who run it successfully on a PBS cluster.
For further info on how to configure your cluster version please follow the documentation [here](http://code.google.com/p/interproscan/wiki/InterProScan5ClusterMode).

### 7.Why does InterProScan 5 use blastall 2.2.6 and 2.2.19?

InterProScan 5 contains the same versions of blastall as used by the member database analyses, so that the output results returned are as the member database intended. The PIRSF and Panther analyses use blastall 2.2.6, ProDom uses 2.2.19. There is a small chance that using different versions of blastall will have a slight effect on the output results. If you are having problems running the provided versions of blastall on your system, please follow these [instructions](http://code.google.com/p/interproscan/wiki/CompilingBinaries).

### 8.Did you know that Galaxy has a wrapper for InterProScan 5?

You want to add InterProScan (I5) to your [Galaxy](http://galaxyproject.org/) analysis pipeline. Please find the wrapper for InterProScan 5 on [GitHub](https://github.com/peterjc/bgruening_galaxytools/tree/master/iprscan5).

Using I5 with Galaxy, the cluster integration is done via Galaxy, which means you cannot use I5's inbuilt CLUSTER mode.

#### Documentation and contact details
Galaxy Tool Shed link for InterProScan 5:
http://toolshed.g2.bx.psu.edu/view/bgruening/interproscan5

Contact: Bjoern Gruening (bjoern.gruening@gmail.com)

#### Publication
Peter J.A. Cock, Björn A. Grüning, Konrad Paszkiewicz and Leighton Pritchard (2013).
Galaxy tools and workflows for sequence analysis with applications in molecular plant pathology. PeerJ 1:e167
(http://dx.doi.org/10.7717/peerj.167)

### 9.I get Java errors on running InterProScan 5

If a simple test of InterProScan 5 fails please check your installed version of Java is suitable, see [installation requirements](http://code.google.com/p/interproscan/wiki/InstallationRequirements) for more details.

### 10.How to analyse a huge amount of protein sequences (>3000)?
The following guidance I would say is good practice, when you use InterProScan 5 to annotate large sequence sets.
To give you an example about InterProScan's run time, inhouse we are able to annotate a complete Escherichia coli proteome (~3.000 protein sequences) on our farm (CLUSTER mode) within ~3hours.

If you want to annotate huge ammounts of protein sequences we would strongly recommend to chunk your input sequences into chunks for lets say 3000 sequences. If you are analysing nucleic acid sequences, the chunk size should be even smaller. And then you would run individual InterProScan jobs for each chunk file. That way you make sure you get intermediate results and if lets say your InterProScan program crashes on half way you do not lose everything.
