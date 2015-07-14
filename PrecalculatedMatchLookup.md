# Introduction

InterProScan uses a lookup service to check whether or not a protein submitted to it has been encountered before and, therefore, if matches exist.  (see "How to Run" in User documentation). This generic mechanism is based upon a REST web service that retrieves data from a [BerkeleyDB](http://en.wikipedia.org/wiki/Berkeley_DB) database.

The client to this service is built into the InterProScan 5 software, to allow lookup from the web service. The web service can be installed and run "out of the box", using [Jetty](http://jetty.codehaus.org/jetty/).

The service support two simple queries:
  1. "Do these sequences need to be analysed?" This query returns protein sequences that have **not** been analysed previously.  Proteins are considered to have been analysed previously even if they have no matches.
    * **Input**: Set of protein sequence MD5 checksums
    * **Output**: MD5 checksums of proteins that have **not** been analysed previously
  1. "What are the matches for these sequences?"
    * **Input**: Set of protein sequence MD5 checksums
    * **Output**: Simple "BekerkeleyMatchXML" document containing all matches.

Both of these services are used in I5 - the former to ensure that protein sequences with no matches are not re-analysed needlessly.

# Incorporation into InterProScan 5

The hook into this service is from the [ProteinLoader](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/ProteinLoader.java) class, into which is injected a [BerkeleyPrecalculatedProteinLookup](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/BerkeleyPrecalculatedProteinLookup.java), which is an implementation of the [PrecalculatedProteinLookup](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/PrecalculatedProteinLookup.java) interface.

A [MatchHttpClient](http://code.google.com/p/interproscan/source/browse/trunk/core/precalcmatches/client/src/main/java/uk/ac/ebi/interpro/scan/precalc/client/MatchHttpClient.java) instance is injected into the [BerkeleyPrecalculatedProteinLookup](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/BerkeleyPrecalculatedProteinLookup.java) class, which is used to query the web service.  The client is configured from properties to set the URL of the web service, should users wish to install the web service locally.

The [BerkeleyPrecalculatedProteinLookup](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/BerkeleyPrecalculatedProteinLookup.java) then uses the client to query for pre-calculated matches / proteins that have been previously analysed.  Complete InterProScan 5 Protein objects with a set of Matches are returned from the [BerkeleyPrecalculatedProteinLookup](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/BerkeleyPrecalculatedProteinLookup.java) to the [ProteinLoader](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/ProteinLoader.java) instance.  The [ProteinLoader](http://code.google.com/p/interproscan/source/browse/trunk/core/business/src/main/java/uk/ac/ebi/interpro/scan/business/sequence/ProteinLoader.java) then persists these matches and ensures that the Protein objects included are **not** scheduled for reanalysis.
