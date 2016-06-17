* [Matchmaker Exchange](https://github.com/MatchmakerExchange)
* [Matchmaker Exchange Reference Server](https://github.com/MatchmakerExchange/reference-server/)
* [Documentation for the MatchmakerExchange APIs](https://github.com/ga4gh/mme-apis)

Discussion on [#mme](https://biohack16.slack.com/messages/mme/)

## Connecting MME servers (Soichi, Sadahiro, Fujiwara)
* J-RARE patient registry (Soichi)
  * MME node running with test data of Marphan syndrome patients
  * Test data of Marphan syndrome patients in JSON format
    * [Sample JSON file](https://github.com/ga4gh/mme-apis/blob/hotfix/v1.0b/testing/benchmark_patients.json)
  * Contact (name, institution, href), sex, age of onset, disorders, features (116 HPO terms related to Marphan syndrome in phenotype_annotation.tab provided at http://human-phenotype-ontology.github.io/downloads.html)
  * Will prepare "real" data by using J-RARE patient registry data.
* IRUD (Sadahiro)
  * Exchanged API key to connect to PhenomeCentral
* CaseReportMatcher (Fujiwara)
  * Mostly set up
  * https://drive.google.com/open?id=0B5192msy6btAOVhYYUdpLUVVX0U

## Privacy protection (Masanobu, Hiroki)
* Created prototype using homomorphic encryption (inner product) to not disclose query (Masanobu, Hiroki): [GitHub repo](https://github.com/cBioLab/secure-innerproduct)
* ~45 sec to encrypt the query + ~25 sec/1000 patients on server
* Currently return the numerator of the Jaccard metric for the phenotype similarity score

## Cancer genome medicine matching (Mizuki, Yoshinobu)
* Draft proposal (Mizuki, Yoshinobu)
  * [Spreadsheet](https://goo.gl/jxa6nR)
  * [Cancer patients](https://goo.gl/euNRdv)
    * Sample data: [[LU1](https://goo.gl/8advaJ)] [[LU9](https://goo.gl/j8nm0F)] [[MO10](https://goo.gl/Ck1jPa)]
  * [Clinical trials](https://goo.gl/KwPqbs)
    * Sample data: [[CT8](https://goo.gl/tjGR85)] [[CT13](https://goo.gl/3emBna)] [[CT15](https://goo.gl/XwUr9y)]
    * (The concept of this is different from that of the original MME API. In this case, search request will be performed using above patient data against this clinical trial data. Search response will be a list of clinical trials that the patient potentially can be enrolled.)
* Notes:
  * Benedict Paten: should discuss proposal with Obi Griffith and Nuria Lopez-Bigas
  * Look into HL7 FHIR, e.g. https://www.hl7.org/fhir/medicationadministration.html
  * Current GA4GH metadata https://github.com/ga4gh/schemas/blob/master/src/main/proto/ga4gh/metadata.proto 
  * Draft version of MME API proposal, with filtering: https://github.com/ga4gh/mme-apis/blob/version2-mock/version2/overview.md 
* References (vocabularies, ontologies, ...)
  * NCI Thesaurus [[NCI](https://ncit.nci.nih.gov/ncitbrowser/pages/home.jsf)] [[BioPortal](http://bioportal.bioontology.org/ontologies/NCIT)] (cancer)
  * Paper from Obi Griffith [paper] (cancer genome med)
  * ISBER [SPREC](http://www.isber.org/?page=SPREC) -> acceptable quality for temp use
  * OMIABIS [[GitHub](https://github.com/OMIABIS/omiabis-dev)] [[Ontobee](http://www.ontobee.org/ontology/OMIABIS)] [[paper](https://jbiomedsem.biomedcentral.com/articles/10.1186/2041-1480-4-23)] (Ontology)
  * OBIB [[GitHub](https://github.com/biobanking/biobanking/wiki)] [[BioPortal](https://bioportal.bioontology.org/ontologies/OBIB)] (Ontology for Biobanking)
  * [eagle-i](https://www.eagle-i.net/)
* To do:
  * Support HGVS?
  * Support boolean query language

## Links
* Seminar presentation: [Exchanging case summaries to discover rare disease cohorts across organizations](https://docs.google.com/presentation/d/1rx8oFy1BKM5nYy6_K9f7za2AMZp-9ztHninc33zUg3Q/edit?usp=sharing)
* [Cancer genetics proposal spreadsheet](https://goo.gl/jxa6nR)
  * [Cancer patient data model](https://goo.gl/euNRdv)
  * [Clinical trial data model](https://goo.gl/KwPqbs)
* [CaseReportMatcher](https://drive.google.com/open?id=0B5192msy6btAOVhYYUdpLUVVX0U) for finding relevant MEDLINE articles