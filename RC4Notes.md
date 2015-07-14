## Notes

  * For convenience there is a fasta file (`test_proteins.fasta`) provided in the installation folder that you can use for testing, containing three protein sequences that have matches to most of the member databases.  Try analysing its contents using the command line:
```
./interproscan.sh -i ./test_proteins.fasta -b ./test
```
  * You can supply any fasta file containing protein sequences as input to this version of InterProScan.  It is recommended that you limit the number of sequences in the fasta file to a few hundred at most, which may take in the order of 30 minutes or so to analyse.
  * **Superfamily analysis**: InterProScan 5RC4 incorporates Superfamily version 1.75, which uses HMMER version 3, giving a massive speed increase over previous versions of Superfamily.  The version of Superfamily currently used in InterPro is version 1.73, which uses HMMER version 2.  You may therefore notice a difference in the Superfamily matches reported by InterProScan 5, when compared with the InterPro database.
