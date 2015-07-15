InterProScan v4.x is widely used in the community and we are aware that its retirement will cause some inconvenience to users.  To try to make the migration to v5 as painless as possible, we have created this wiki page to describe the important changes between v4.x and v5 that will need to be taken into account.

# Instructions

## Commandline changes

| **v4** | **v5** (short option) | **Description** |
|:-------|:----------------------|:----------------|
| -cli   | n/a                   | InterProScan v4 could be run either on the commandline or via cgi (the web interface).  InterProScan v5 only has a command line and therefore the -cli option from v4 is obsolete |
| -appl  | -appl                 | In both versions, when this option is omitted, all configured applications are run by default. In v4, a separate -appl option was given per individual applicaton (e.g. "-appl hmmpfam -appl hmmtigr"). The same is true in v5 (e.g. "-appl Pfam-27.0 -appl TIGRFAM-13.0"), or alternatively a single -appl option can be given with a comma-separated list of the applications after it (e.g. "-appl PfamA,TIGRFAM"). Including the version number of each analysis in v5 is optional|
| -o     | -o                    | unchanged behaviour between versions - writes to output file.  However, v4 would write to STDOUT but v5 does not. |
| -trtable num	| n/a                   | Obsolete in v5 (and hasn't been used in v4 for some time) |
| -nocrc | -dp                   | Same functionality - stops InterProScan from checking if pre-calculated matches exist for a query protein. Main difference is that -nocrc calculated a crc64 and queried an XML file, -dp calculates an MD5 and queries a Berkeley DB |
| -email | n/a                   | Obsolete in v5  |
| -format | -f                    | Same functionality - specifies which output format(s) to output, however, the formats available are different between the two versions (see below and InterProScan5OutputFormats for details.)|
| -verbose | n/a                   | Obsolete in v5 (logging can be configured but not on the command-line) |
| -help  | n/a                   | Help/usage instructions can be displayed in v5 by just running the interproscan.sh script without any options |
| -altjobs | n/a                   | Run all jobs sequentially (one after the other) rather than in parallel.  Obsolete in v5 (but number of jobs launched and resource usage can be configured in other ways)|

All other options are unchanged in behaviour

## Output format changes

Whilst there are some new [output formats](InterProScan5OutputFormats.md) in InterProScan 5, some of the older v4 formats have either been modified or have been discontinued.  These are summarised below:

| **v4** | **v5** | **Description** |
|:-------|:-------|:----------------|
| raw    |        | tab-separated raw format has been replaced by tsv in v5 (see below)|
| xml    | xml    | the old XML format used in v4 is no longer supported and is replaced by a new XML format which is much richer and can be used to generate all other formats. You will find the new XML Schema Definition (XSD) [here](http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5/). |
| ebixml |        | Discontinued    |
| html   | html   | The HTML option from v5 produces a page which is the same as the current InterPro web interface |
| txt    |        | Discontinued    |
|        | svg    | Scalar Vector Graphic ouput, new to v5 |
|        | tsv    | Tab-separated format.  This is subtley different to raw format, as it has MD5 instead of CRC64 and only displays GO terms in a pipe-delimited column.  It also contains an additional column for pathway information, if that was requested |
|        | gff3   | GFF3 format, new to v5 |

Note that from 5RC7 onwards, some of the v4 formats can be obtained by running InterProScan in "convert" mode.  [See the documentation](InterProScan5ConvertMode.md) for more details.

## Examples

1) Running a protein sequence vs SMART and Panther databases, looking up  InterPro entry information and GO terms in tab-delimited format without using the look-up service

**v4.8**
```
iprscan -cli -i input.seq -o input.out -appl hmmsmart -appl hmmpanther  -iprlookup -goterms -format raw -nocrc
```

