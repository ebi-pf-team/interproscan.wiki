# Output Formats

In this version of InterProScan, you can retrieve output in any of the following five formats:

  * TSV: A simple tab-delimited file format
  * XML: The "IMPACT" XML format ([XSD available here](http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5)).
  * JSON: Full output of results in JSON format
  * GFF3: The [GFF 3.0](http://gmod.org/wiki/GFF#GFF3_Format) format
  * HTML: An HTML representation of the protein matches
  * SVG: An Scalable Vector Graphics representation of the protein matches

InterProScan 5 can output results for protein and nucleotide sequences in all formats. **Please note** you can only trace protein match positions to the original nucleotide sequence with GFF3, XML and JSON outputs.

You can override the default output formats using the **-f** option, e.g.:

```
./interproscan.sh -f XML -f HTML -i /path/to/sequences.fasta -b /path/to/output_file
```
or
```
./interproscan.sh -f XML, HTML -i /path/to/sequences.fasta -b /path/to/output_file
```

These two equivalent commands will output the results in XML and HTML format.

## Tab-separated values format (TSV)

Basic tab delimited format. Outputs only those sequences with domain matches.

### Example Output
```
P51587	14086411a2cdf1c4cba63020e1622579	3418	Pfam	PF09103	BRCA2, oligonucleotide/oligosaccharide-binding, domain 1	2670	2799	7.9E-43	T	15-03-2013
P51587	14086411a2cdf1c4cba63020e1622579	3418	ProSiteProfiles	PS50138	BRCA2 repeat profile.	1002	1036	0.0	T	18-03-2013	IPR002093	BRCA2 repeat	GO:0005515|GO:0006302
P51587	14086411a2cdf1c4cba63020e1622579	3418	Gene3D	G3DSA:2.40.50.140		2966	3051	3.1E-52	T	15-03-2013
...
```

The TSV format presents the match data in columns as follows:

  1. Protein Accession (<font color='339999'>e.g. P51587</font>)
  1. Sequence MD5 digest (<font color='339999'>e.g. 14086411a2cdf1c4cba63020e1622579</font>)
  1. Sequence Length (<font color='339999'>e.g. 3418</font>)
  1. Analysis (<font color='339999'>e.g. Pfam / PRINTS / Gene3D</font>)
  1. Signature Accession (<font color='339999'>e.g. PF09103 / G3DSA:2.40.50.140</font>)
  1. Signature Description (<font color='339999'>e.g. BRCA2 repeat profile</font>)
  1. Start location
  1. Stop location
  1. Score - is the e-value (or score) of the match reported by member database method (<font color='339999'>e.g. 3.1E-52</font>)
  1. Status - is the status of the match (T: true)
  1. Date - is the date of the run
  1. (InterPro annotations - accession (e.g. IPR002093) - optional column; only displayed if -iprlookup option is switched on)
  1. (InterPro annotations - description (e.g. BRCA2 repeat) - optional column; only displayed if -iprlookup option is switched on)
  1. (GO annotations (e.g. GO:0005515) - optional column; only displayed if --goterms option is switched on)
  1. (Pathways annotations (e.g. REACT\_71) - optional column; only displayed if --pathways option is switched on)

## Per Residue annotation: Tab-separated values format (TSV.SITES)
 if the following option is used: `-etra,--enable-tsv-residue-annot`   
### Example Output
```
UPI0002E0D40B	f91cb3cf61f2d7c7f5aaf6ea04e07868	370	SFLD-4	SFLDS00057	46	367	1	T	60	60	 nucleophile
UPI0002E0D40B	f91cb3cf61f2d7c7f5aaf6ea04e07868	370	CDD-3.16	cd08964	50	364	51	Y	271	271	homotetramer interface
...
```
 The TSV Per Residue annotation format presents the residue sites data in columns as follows:

  1. Protein Accession (<font color='339999'>e.g. P51587</font>)
  1. Sequence MD5 digest (<font color='339999'>e.g. 14086411a2cdf1c4cba63020e1622579</font>)
  1. Sequence Length (<font color='339999'>e.g. 3418</font>)          
  1. Analysis (<font color='339999'>e.g. CDD / SFLD </font>)
  1. Signature Accession (<font color='339999'>e.g. SFLDS00057 / cd08964</font>)
  1. Start Location   
  1. Stop Location       
  1. Number of Residue Sites           
  1. Residue Name 
  1. Residue Start Position                           
  1. Residue End Position                            
  1. Residue Description            Residue description

## Extensible Markup Language (XML)

XML representation of the matches - this is the richest form of the data. The XML Schema Definition (XSD) is available [here](http://www.ebi.ac.uk/interpro/legacy/resources/schemas/interproscan5).

### Example Output
```
<?xml version="1.0" encoding="UTF-8"?><protein-matches xmlns="http://www.ebi.ac.uk/interpro/resources/schemas/interproscan5" interProScanVersion="5.41-78.0">
  <protein>
    <sequence md5="14086411a2cdf1c4cba63020e1622579">LEIDDSCGTRRCTTSLIKEQESSQASTEECEKNKQDTITTKKYI</sequence>
    <xref id="UPI0000053473" name="UPI0000053473 status=active"/>
    <matches>    
      <hmmer3-match evalue="1.3E-53" score="180.4">
        <signature ac="PF09104" desc="BRCA2, oligonucleotide/oligosaccharide-binding, domain 3" name="BRCA-2_OB3">
          <entry ac="IPR015188" desc="BRCA2, OB3" name="BRCA2_OB_3" type="DOMAIN">
            <pathway-xref db="Reactome" id="R-HSA-5693554" name="Resolution of D-loop Structures through Synthesis-Dependent Strand Annealing (SDSA)"/>
            <pathway-xref db="Reactome" id="R-HSA-5693568" name="Resolution of D-loop Structures through Holliday Junction Intermediates"/>
            <pathway-xref db="Reactome" id="R-HSA-5693616" name="Presynaptic phase of homologous DNA pairing and strand exchange"/>
            <pathway-xref db="Reactome" id="R-HSA-912446" name="Meiotic recombination"/>
            <pathway-xref db="Reactome" id="R-HSA-5693579" name="Homologous DNA Pairing and Strand Exchange"/>
            <pathway-xref db="Reactome" id="R-HSA-5685942" name="HDR through Homologous Recombination (HRR)"/>
          </entry>
          <signature-library-release library="PFAM" version="32.0"/>
        </signature>
        <model-ac>PF09104</model-ac>
        <locations>
          <hmmer3-location env-end="3186" env-start="3052" post-processed="true" score="176.8" evalue="1.7E-52" hmm-start="1" hmm-end="138" hmm-length="139" hmm-bounds="N_TERMINAL_COMPLETE" start="3052" end="3185">
            <location-fragments>
              <hmmer3-location-fragment start="3052" end="3185" dc-status="CONTINUOUS"/>
            </location-fragments>
          </hmmer3-location>
        </locations>
      </hmmer3-match>
      <hmmer3-match evalue="5.5E-20" score="71.3">
        <signature ac="PF09121" desc="Tower" name="Tower">
          <entry ac="IPR015205" desc="Tower domain" name="Tower_dom" type="DOMAIN">
            <pathway-xref db="Reactome" id="R-HSA-5693579" name="Homologous DNA Pairing and Strand Exchange"/>
            <pathway-xref db="Reactome" id="R-HSA-912446" name="Meiotic recombination"/>
            <pathway-xref db="Reactome" id="R-HSA-5693616" name="Presynaptic phase of homologous DNA pairing and strand exchange"/>
            <pathway-xref db="Reactome" id="R-HSA-5693554" name="Resolution of D-loop Structures through Synthesis-Dependent Strand Annealing (SDSA)"/>
            <pathway-xref db="Reactome" id="R-HSA-5693568" name="Resolution of D-loop Structures through Holliday Junction Intermediates"/>
            <pathway-xref db="Reactome" id="R-HSA-5685942" name="HDR through Homologous Recombination (HRR)"/>
          </entry>
          <signature-library-release library="PFAM" version="32.0"/>
        </signature>
        <model-ac>PF09121</model-ac>
        <locations>
          <hmmer3-location env-end="2872" env-start="2831" post-processed="true" score="69.7" evalue="1.7E-19" hmm-start="1" hmm-end="42" hmm-length="42" hmm-bounds="COMPLETE" start="2831" end="2872">
            <location-fragments>
              <hmmer3-location-fragment start="2831" end="2872" dc-status="CONTINUOUS"/>
            </location-fragments>
          </hmmer3-location>
        </locations>
      </hmmer3-match>
 
      <hmmer3-match evalue="1.5E-99" score="334.0">
        <signature ac="G3DSA:1.10.132.40">
          <signature-library-release library="GENE3D" version="4.2.0"/>
        </signature>
        <model-ac>1miuA04</model-ac>
        <locations>
          <hmmer3-location env-end="3043" env-start="2800" post-processed="true" score="334.0" evalue="1.5E-99" hmm-start="1" hmm-end="230" hmm-length="134" hmm-bounds="INCOMPLETE" start="2832" end="2966">
            <location-fragments>
              <hmmer3-location-fragment start="2832" end="2966" dc-status="CONTINUOUS"/>
            </location-fragments>
          </hmmer3-location>
        </locations>
      </hmmer3-match>
      <hmmer3-match evalue="1.5E-99" score="334.0">
        <signature ac="G3DSA:2.40.50.140">
          <signature-library-release library="GENE3D" version="4.2.0"/>
        </signature>
        <model-ac>1miuA03</model-ac>
        <locations>
          <hmmer3-location env-end="3043" env-start="2800" post-processed="true" score="334.0" evalue="1.5E-99" hmm-start="1" hmm-end="230" hmm-length="117" hmm-bounds="N_TERMINAL_COMPLETE" start="2800" end="3043">
            <location-fragments>
              <hmmer3-location-fragment start="2800" end="2831" dc-status="C_TERMINAL_DISC"/>
              <hmmer3-location-fragment start="2967" end="3043" dc-status="N_TERMINAL_DISC"/>
            </location-fragments>
          </hmmer3-location>
        </locations>
      </hmmer3-match>    
      <mobidblite-match>
        <signature ac="mobidb-lite" desc="consensus disorder prediction" name="disorder_prediction">
          <signature-library-release library="MOBIDB_LITE" version="2.0"/>
        </signature>
        <model-ac>mobidb-lite</model-ac>
        <locations>
          <mobidblite-location sequence-feature="" start="37" end="68">
            <location-fragments>
              <mobidblite-location-fragment start="37" end="68" dc-status="CONTINUOUS"/>
            </location-fragments>
          </mobidblite-location>
        </locations>
      </mobidblite-match>
   
      <rpsblast-match>
        <signature ac="cd04494" desc="BRCA2DBD_OB2" name="BRCA2DBD_OB2">
          <signature-library-release library="CDD" version="3.17"/>
        </signature>
        <model-ac>cd04494</model-ac>
        <locations>
          <rpsblast-location evalue="9.95765E-108" score="342.892" start="2804" end="3054">
            <location-fragments>
              <rpsblast-location-fragment start="2804" end="3054" dc-status="CONTINUOUS"/>
            </location-fragments>
            <sites>
              <rpsblast-site description="ssDNA binding site" numLocations="7">
                <site-locations>
                  <site-location residue="W" start="2990" end="2990"/>
                  <site-location residue="F" start="2841" end="2841"/>
                  <site-location residue="A" start="3028" end="3028"/>
                </site-locations>
              </rpsblast-site>
            </sites>
          </rpsblast-location>
        </locations>
      </rpsblast-match>     
      <superfamilyhmmer3-match evalue="2.88E-57">
        <signature ac="SSF81878" name="BRCA2 tower domain">
          <signature-library-release library="SUPERFAMILY" version="1.75"/>
        </signature>
        <model-ac>0040952</model-ac>
        <locations>
          <superfamilyhmmer3-location hmm-length="136" start="2831" end="2967">
            <location-fragments>
              <superfamilyhmmer3-location-fragment start="2831" end="2967" dc-status="CONTINUOUS"/>
            </location-fragments>
          </superfamilyhmmer3-location>
        </locations>
      </superfamilyhmmer3-match>
    </matches>
  </protein>
</protein-matches>

```

## JavaScript Object Notation (JSON)

JSON representation of the matches - an alternative to XML format. As new releases are made public, the changes to the expected JSON format are documented in [JSON output format history](JSONOutputFormatHistory).

### Example Output
```
{
 "interproscan-version": "5.41-78.0",
"results": [ {
  "sequence" : "INTQALLSGSTGEKQFISVSESTRTAPTSSEDYLRLKRRCTTSLIKEQESSQASTEECEKNKQDTITTKKYI",
  "md5" : "14086411a2cdf1c4cba63020e1622579",
  "matches" : [ {
    "signature" : {
      "accession" : "PF09104",
      "name" : "BRCA-2_OB3",
      "description" : "BRCA2, oligonucleotide/oligosaccharide-binding, domain 3",
      "signatureLibraryRelease" : {
        "library" : "PFAM",
        "version" : "32.0"
      },
      "entry" : {
        "accession" : "IPR015188",
        "name" : "BRCA2_OB_3",
        "description" : "BRCA2, OB3",
        "type" : "DOMAIN",
        "goXRefs" : [ ],
        "pathwayXRefs" : [ {
          "name" : "Resolution of D-loop Structures through Synthesis-Dependent Strand Annealing (SDSA)",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693554"
        }, {
          "name" : "Resolution of D-loop Structures through Holliday Junction Intermediates",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693568"
        }, {
          "name" : "Presynaptic phase of homologous DNA pairing and strand exchange",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693616"
        }, {
          "name" : "Meiotic recombination",
          "databaseName" : "Reactome",
          "id" : "R-HSA-912446"
        }, {
          "name" : "Homologous DNA Pairing and Strand Exchange",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693579"
        }, {
          "name" : "HDR through Homologous Recombination (HRR)",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5685942"
        } ]
      }
    },
    "locations" : [ {
      "start" : 3052,
      "end" : 3185,
      "hmmStart" : 1,
      "hmmEnd" : 138,
      "hmmLength" : 139,
      "hmmBounds" : "N_TERMINAL_COMPLETE",
      "evalue" : 1.7E-52,
      "score" : 176.8,
      "envelopeStart" : 3052,
      "envelopeEnd" : 3186,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 3052,
        "end" : 3185,
        "dc-status" : "CONTINUOUS"
      } ]
    } ],
    "evalue" : 1.3E-53,
    "score" : 180.4,
    "model-ac" : "PF09104"
  },{
    "signature" : {
      "accession" : "PF00634",
      "name" : "BRCA2",
      "description" : "BRCA2 repeat",
      "signatureLibraryRelease" : {
        "library" : "PFAM",
        "version" : "32.0"
      },
      "entry" : {
        "accession" : "IPR002093",
        "name" : "BRCA2_repeat",
        "description" : "BRCA2 repeat",
        "type" : "REPEAT",
        "goXRefs" : [ ],
        "pathwayXRefs" : [ {
          "name" : "Homologous DNA Pairing and Strand Exchange",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693579"
        }, {
          "name" : "Resolution of D-loop Structures through Holliday Junction Intermediates",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693568"
        }, {
          "name" : "Resolution of D-loop Structures through Synthesis-Dependent Strand Annealing (SDSA)",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693554"
        }, {
          "name" : "Meiotic recombination",
          "databaseName" : "Reactome",
          "id" : "R-HSA-912446"
        }, {
          "name" : "Presynaptic phase of homologous DNA pairing and strand exchange",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5693616"
        }, {
          "name" : "HDR through Homologous Recombination (HRR)",
          "databaseName" : "Reactome",
          "id" : "R-HSA-5685942"
        } ]
      }
    },
    "locations" : [ {
      "start" : 2053,
      "end" : 2083,
      "hmmStart" : 2,
      "hmmEnd" : 32,
      "hmmLength" : 33,
      "hmmBounds" : "INCOMPLETE",
      "evalue" : 1.1E-6,
      "score" : 28.1,
      "envelopeStart" : 2052,
      "envelopeEnd" : 2084,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 2053,
        "end" : 2083,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1004,
      "end" : 1035,
      "hmmStart" : 2,
      "hmmEnd" : 33,
      "hmmLength" : 33,
      "hmmBounds" : "C_TERMINAL_COMPLETE",
      "evalue" : 3.0E-9,
      "score" : 36.4,
      "envelopeStart" : 1003,
      "envelopeEnd" : 1035,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1004,
        "end" : 1035,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1665,
      "end" : 1695,
      "hmmStart" : 1,
      "hmmEnd" : 31,
      "hmmLength" : 33,
      "hmmBounds" : "N_TERMINAL_COMPLETE",
      "evalue" : 2.0E-9,
      "score" : 37.0,
      "envelopeStart" : 1665,
      "envelopeEnd" : 1696,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1665,
        "end" : 1695,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1422,
      "end" : 1453,
      "hmmStart" : 1,
      "hmmEnd" : 32,
      "hmmLength" : 33,
      "hmmBounds" : "N_TERMINAL_COMPLETE",
      "evalue" : 3.6E-9,
      "score" : 36.1,
      "envelopeStart" : 1422,
      "envelopeEnd" : 1454,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1422,
        "end" : 1453,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1973,
      "end" : 2004,
      "hmmStart" : 2,
      "hmmEnd" : 33,
      "hmmLength" : 33,
      "hmmBounds" : "C_TERMINAL_COMPLETE",
      "evalue" : 3.0E-10,
      "score" : 39.6,
      "envelopeStart" : 1973,
      "envelopeEnd" : 2004,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1973,
        "end" : 2004,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1518,
      "end" : 1550,
      "hmmStart" : 1,
      "hmmEnd" : 33,
      "hmmLength" : 33,
      "hmmBounds" : "COMPLETE",
      "evalue" : 1.0E-11,
      "score" : 44.3,
      "envelopeStart" : 1518,
      "envelopeEnd" : 1550,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1518,
        "end" : 1550,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1213,
      "end" : 1245,
      "hmmStart" : 1,
      "hmmEnd" : 33,
      "hmmLength" : 33,
      "hmmBounds" : "COMPLETE",
      "evalue" : 1.3E-11,
      "score" : 43.9,
      "envelopeStart" : 1213,
      "envelopeEnd" : 1245,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1213,
        "end" : 1245,
        "dc-status" : "CONTINUOUS"
      } ]
    }, {
      "start" : 1840,
      "end" : 1868,
      "hmmStart" : 3,
      "hmmEnd" : 31,
      "hmmLength" : 33,
      "hmmBounds" : "INCOMPLETE",
      "evalue" : 2.3E-4,
      "score" : 20.7,
      "envelopeStart" : 1838,
      "envelopeEnd" : 1869,
      "postProcessed" : true,
      "location-fragments" : [ {
        "start" : 1840,
        "end" : 1868,
        "dc-status" : "CONTINUOUS"
      } ]
    } ],
    "evalue" : 2.2E-82,
    "score" : 270.3,
    "model-ac" : "PF00634"
  }, {
    "signature" : {
      "accession" : "mobidb-lite",
      "name" : "disorder_prediction",
      "description" : "consensus disorder prediction",
      "signatureLibraryRelease" : {
        "library" : "MOBIDB_LITE",
        "version" : "2.0"
      },
      "entry" : null
    },
    "locations" : [ {
      "start" : 3398,
      "end" : 3418,
      "location-fragments" : [ {
        "start" : 3398,
        "end" : 3418,
        "dc-status" : "CONTINUOUS"
      } ],
      "sequence-feature" : "Polyampholyte"
    } ],
    "model-ac" : "mobidb-lite"
  } ],
  "xref" : [ {
    "name" : "UPI0000053473 status=active",
    "id" : "UPI0000053473"
  } ]
} ]
}

```

## Generic Feature Format Version 3 (GFF3)

The GFF3 format is a flat tab-delimited file, which is much richer then the TSV output format. It allows you to trace back from matches to predicted proteins and to nucleic acid sequences. It also contains a FASTA format representation of the predicted protein sequences and their matches. You will find a documentation of all the columns and attributes used on http://www.sequenceontology.org/gff3.shtml.

**Please note** in GFF3 sequence identifiers "...may contain any characters, but must escape any characters not in the set..." (1)
```
a-zA-Z0-9.:^*$@!+_?-|.
```
1. http://www.sequenceontology.org/gff3.shtml

### Example Output

```
##gff-version 3
##feature-ontology http://song.cvs.sourceforge.net/viewvc/song/ontology/sofa.obo?revision=1.269
##interproscan-version 5.26-65.0
##sequence-region AACH01000027 1 1347
##seqid|source|type|start|end|score|strand|phase|attributes
AACH01000027	provided_by_user	nucleic_acid	1	1347	.	+	.	Name=AACH01000027;md5=b2a7416cb92565c004becb7510f46840;ID=AACH01000027
AACH01000027	getorf	ORF	1	1347	.	+	.	Name=AACH01000027.2_21;Target=pep_AACH01000027_1_1347 1 449;md5=b2a7416cb92565c004becb7510f46840;ID=orf_AACH01000027_1_1347
AACH01000027	getorf	polypeptide	1	449	.	+	.	md5=fd0743a673ac69fb6e5c67a48f264dd5;ID=pep_AACH01000027_1_1347
AACH01000027	Pfam	protein_match	84	314	1.2E-45	+	.	Name=PF00696;signature_desc=Amino acid kinase family;Target=null 84 314;status=T;ID=match$8_84_314;Ontology_term="GO:0008652";date=15-04-2013;Dbxref="InterPro:IPR001048","Reactome:REACT_13"
##sequence-region 2
...
>pep_AACH01000027_1_1347
LVLLAAFDCIDDTKLVKQIIISEIINSLPNIVNDKYGRKVLLYLLSPRDPAHTVREIIEV
LQKGDGNAHSKKDTEIRRREMKYKRIVFKVGTSSLTNEDGSLSRSKVKDITQQLAMLHEA
GHELILVSSGAIAAGFGALGFKKRPTKIADKQASAAVGQGLLLEEYTTNLLLRQIVSAQI
LLTQDDFVDKRRYKNAHQALSVLLNRGAIPIINENDSVVIDELKVGDNDTLSAQVAAMVQ
ADLLVFLTDVDGLYTGNPNSDPRAKRLERIETINREIIDMAGGAGSSNGTGGMLTKIKAA
TIATESGVPVYICSSLKSDSMIEAAEETEDGSYFVAQEKGLRTQKQWLAFYAQSQGSIWV
DKGAAEALSQYGKSLLLSGIVEAEGVFSYGDIVTVFDKESGKSLGKGRVQFGASALEDML
RSQKAKGVLIYRDDWISITPEIQLLFTEF
...
>match$8_84_314
KRIVFKVGTSSLTNEDGSLSRSKVKDITQQLAMLHEAGHELILVSSGAIAAGFGALGFKK
RPTKIADKQASAAVGQGLLLEEYTTNLLLRQIVSAQILLTQDDFVDKRRYKNAHQALSVL
LNRGAIPIINENDSVVIDELKVGDNDTLSAQVAAMVQADLLVFLTDVDGLYTGNPNSDPR
AKRLERIETINREIIDMAGGAGSSNGTGGMLTKIKAATIATESGVPVYICS
```

## Scalable Vector Graphics (SVG) and HyperText Markup Language (HTML)

InterProScan 5 outputs a single HTML/SVG file for each protein sequence analysed.  The HTML/SVG file(s) are compressed into a single gzipped tar archive (or "tarball") that includes the resources (images, Javascript, style etc) to render the pages/images in a browser or image viewer.  (Note that from version 5RC4, the SVG format has no external dependencies.)

The tarball will be named something similar to:

```
base_output_file_name.html.tar.gz OR base_output_file_name.svg.tar.gz
```

To access the HTML pages/SVG images, unzip the tarball using a command like:

```
tar -xvzf base_output_file_name.html(svg).tar.gz
```

You can then open the unzipped HTML/SVG files in any browser or image viewer (for SVG).

### Example Output
![SVG example output](P51587.svg.png)
