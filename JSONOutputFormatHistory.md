TODO

## InterProScan 5.31-70.0

In InterProScan 5.30-69.0 a MobiDB Lite match would consist of the following output:

```
{
    "signature" : {
      "accession" : "mobidb-lite",
      "name" : "disorder_prediction",
      "description" : "consensus disorder prediction",
      "type" : null,
      "signatureLibraryRelease" : {
        "library" : "MOBIDB_LITE",
        "version" : "1.5"
      },
      "entry" : null
    },
    "locations" : [ {
      "start" : 1508,
      "end" : 1530,
    } ],
    "model-ac" : "mobidb-lite"
  }
```

As of InterProScan 5.31-70.0 the following changes affect the JSON output:
* The 'type' was removed from the 'signature' as these were never populated [applies to all analyses].
* A 'location' may have an optional 'sequence-feature' [only applies to MobiDB Lite locations]
* A 'location' will always consist of one or more 'location-fragments' [applies to all analyses, only Pfam, CATH-Gene3D and SUPERFAMILY can have more than one fragment].

Example new output:

```
{
    "signature" : {
      "accession" : "mobidb-lite",
      "name" : "disorder_prediction",
      "description" : "consensus disorder prediction",
      "signatureLibraryRelease" : {
        "library" : "MOBIDB_LITE",
        "version" : "1.5"
      },
      "entry" : null
    },
    "locations" : [ {
      "start" : 1508,
      "end" : 1530,
      "sequence-feature" : "Polyampholyte",
      "location-fragments" : [ {
        "start" : 1508,
        "end" : 1530,
        "bounds" : "c"
      } ]
    } ],
    "model-ac" : "mobidb-lite"
  }
```


