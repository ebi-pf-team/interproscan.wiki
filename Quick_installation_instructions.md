## Quick installation instructions

Download interproscan-5.19-58.0-64-bit.tar from https://www.ebi.ac.uk/interpro/download.html and unpack it:
```
mkdir my_interproscan
cd my_interproscan
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.19-58.0/interproscan-5.19-58.0-64-bit.tar.gz
wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.19-58.0/interproscan-5.19-58.0-64-bit.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c interproscan-5.19-58.0-64-bit.tar.gz.md5
# Must return *interproscan-5.19-58.0-64-bit.tar.gz: OK*
# If not - try downloading the file again as it may be a corrupted copy.
```
### Extract the tar ball:
```
tar -pxvzf interproscan-5.19-58.0-64-bit.tar.gz
```
### Test run the application
#### Change directory into the installation directory
```
cd interproscan-5.19-58.0
```

#### Test with using the lookup match service
```
./interproscan.sh -i test_all_appl.fasta -o test_all_appl.output.with_lookup.tsv -f tsv
```
After InterProScan completes the analyses, check the results file test_all_appl.output.with_lookup.tsv
#### Test without using the lookup match service
```
./interproscan.sh -i test_all_appl.fasta -dp -o test_all_appl.output.no_lookup.tsv -f tsv
```
After InterProScan completes the analyses, check the results file test_all_appl.output.no_lookup.tsv
