# Open issues in InterProScan 5 RC5

We are aware of the following issues in RC5 which will be fixed as soon as possible.

### 1. Unsupported FASTA header (defline) identifiers

Identifiers which includes periods (.) followed by a number are treated as identifier and version number. Some formats include periods as part of the identifier, which is not interpreted correctly by RC5. We have also noticed cases where underscores in the defline causes InterProScan 5 to die. This mainly happens if you run InterProScan 5 against nucleic acid sequence.

### 2. Relative paths are not support ([Issue 8](http://code.google.com/p/interproscan/issues/detail?id=8))

Relative paths for input files (-i option) or result files (-b option) are not working. InterProScan 5 will always look into or write the results to the installation directory (location where the interproscan.sh bash script is). **Work around:** please use absolute paths.

### 3. Translation stops are not stripped off

Translation stops/asterix at the end of a protein sequence are not stripped off.

### 4. The match lookup service is used for TMHMM, SignalP and Phobius by default

Unfortunately the match lookup service is used by default for TMHMM, SignalP and Phobius, even they are not supported. **Work around:** Please deactivate the match lookup service, by using the -dp option for instance.
