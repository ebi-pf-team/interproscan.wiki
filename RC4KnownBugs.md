# Open issues in InterProScan 5 RC4

We are aware of the following problems in RC4 which will be fixed in the following release.

### 1. Unsupported FASTA header (defline) identifiers

Identifiers which includes periods (.) followed by a number are treated as identifier and version number. Some formats include periods as part of the identifier, which is not interpreted correctly by RC4.
