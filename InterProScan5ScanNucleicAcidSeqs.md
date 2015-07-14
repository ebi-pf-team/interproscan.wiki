## Nucleic acid sequences scan

### The Open Reading Frame prediction tool

InterProScan 5 takes advantage of the Open Reading Frame (ORF) prediction tool [Emboss getorf](http://emboss.sourceforge.net/apps/cvs/emboss/apps/getorf.html). The getorf application itself and all of its dependencies are  integrated in InterProScan. You do not need to install the Emboss package on your own, but you may use a local installation if you wish.

If you want to use a local installation you must edit the interproscan.sh script.  This script sets 2 environment variables for Emboss getorf.  Set these to the correct paths for your installation of Emboss.

```
# set environment variables for getorf
export EMBOSS_ACDROOT=bin/nucleotide
export EMBOSS_DATA=bin/nucleotide
```

### Supported FASTA defline formats

As InterProScan 5 makes usage of the protein prediction tool **EMBOSS getOrf** it needs to follow the common pattern for FASTA deflines (How to define everything after ">"), which is also described on Wikipedia:

http://en.wikipedia.org/wiki/FASTA_format

Everything before the first whitespace will be recognised as the identifier and everything afterwards will be considered to be the description.

```
>UniqueIdentifier Description
```

InterProScan 5 also supports UniProt (http://www.uniprot.org/help/fasta-headers) and NCBI (http://blast.ncbi.nlm.nih.gov/blastcgihelp.shtml) specific header formats, as getOrf does, such as:
```
>gi|129295|sp|P01013|OVAX_CHICK GENE X PROTEIN (OVALBUMIN-RELATED)
```
```
>db|UniqueIdentifier|EntryName ProteinName OS=OrganismName[ GN=GeneName]PE=ProteinExistence SV=SequenceVersion (UniProtKB)
```

### How can I scan nucleic acid sequences in InterProScan 5?

As an example, run the following command:
```
./interproscan.sh -t n -i /path/to/nucleic_acid_sequences.fasta 
```

### Which output formats are supported?

Supported output formats are GFF3 and XML, which allow you to trace back from the match to the position inside your nucleic acid sequence. Other InterProScan 5 output formats like SVG,HTML and TSV are not available for nucleic acid sequence analysis.

### Redundant sequences and identifiers in your FASTA file

InterProScan 5 is able to handle FASTA file entries with the same sequence, but different identifiers. For instance you have the following 2 sequences in your input file:
```
>sequence_1
ABC
>sequence_2
ABC
```
InterProScan 5 will condense these into a single sequence with two identifier cross-references in the XML output file:
```
<nucleotide-sequence>
        <sequence md5="e9b174d63adc63bab79c90fdbc8d1670">ABC</sequence>
        <xref id="sequence_1"/>
        <xref id="sequence_2"/>
        <orf strand="SENSE" start="1" end="3">
...
```
and in the GFF3 output:
```
##sequence-region sequence_1|sequence_2 1 3
sequence_1|sequence_2	provided_by_user	nucleic_acid	1	3
...
```

Entries with the same identifier and the same sequence will be merged into one.

Please note: non unique identifiers are not supported. InterProScan 5 will exit (with exit code 0) and will print out a list of all non unique identifiers.
