# Eutils-JSON Meeting 3/13/2013

## What we need now ([EU-1997](http://jira.be-md.ncbi.nlm.nih.gov/browse/EU-1997))

* `Esummary` is on its way; we also need to get our annotations into the `einfo` and `esearch` DTDs.

* We need a platform where we can do testing, where we can be sure that:
    * We are using the latest cidxgendocsumdtd utility to generate the DTDs
    * We have access to an eutils web service (perhaps the test server
      at http://eutils-int101.be-md.ncbi.nlm.nih.gov:2441 ?)
    * For each database, that we have a `docsuminfo.ini` file to put through
      the `cidxgendocsumdtd` utility, that *matches* the eutils web service XML output
    * Likewise, for `einfo`, `esearch`, that we have DTDs that
      match the the web service XML output

* Then we can move forward with [EU-1992](http://jira.be-md.ncbi.nlm.nih.gov/browse/EU-1992)
  (checking Maxim's tool for `esummary`)
  and [EU-1983](http://jira.be-md.ncbi.nlm.nih.gov/browse/EU-1983) 
  (writing a test script for *all* supported eutils, using `samples.xml`)

## For deployment

* Need to decide on a new location for the DTDs, that can be updated whenever
  the data format is updated.  Scope: this apply just to `esummary`, or to 
  `einfo` and `esearch` as well?
    * That new location needs to be specified in the doctype declaration by each
      XML instance document 
    * Should it be versioned, or should we reuse the same URL?  This depends on 
      whether or not users are likely to want to save XML results locally, and
      validate them later.

* Need to control when a new format is released:  that these things happen
  simultaneously (or not at all, if the test fails):
    * The format of the XML data produced by the web service changes
    * The DTD is updated
    * The -2json.xsl transforms are integrated, and the JSON format matches
      the new DTD.

## What about `efetch` pubmed?

* Can we get our annotations into those DTDs?
* If not, where will the annotations live.