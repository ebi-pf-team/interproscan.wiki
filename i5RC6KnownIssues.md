# Open issues in InterProScan 5 RC6

We are aware of the following issues in 5RC6 which will be fixed as soon as possible.

### 1. Unsupported FASTA header (defline) identifiers (Issue 13 (on Google Code))

Identifiers which includes periods (.) followed by a number are treated as identifier and version number. Some formats include periods as part of the identifier, which is not interpreted correctly by RC5. We have also noticed cases where underscores in the defline causes InterProScan 5 to die. This mainly happens if you run InterProScan 5 against nucleic acid sequence.

### 2. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

### 3. Problems building InterProScan from source

We are aware that on some Ubuntu machines, some of the tests in uk.ac.ebi.interpro.scan.persistence package fail when you compile InterProScan.
