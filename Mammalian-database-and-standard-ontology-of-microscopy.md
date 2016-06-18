## Participants
* Satoshi Kume
* Hiroshi Masuya
* [Norio Kobayashi](https://github.com/norikoba)  (@norikoba on Slack)

## Presentation slides
* 14 Jun 2016 version 0.1: https://github.com/kumeS/BHK2016/blob/master/OME_RDF_BH2016_02.pdf
* 17 Jun 2016 version 0.2: https://github.com/kumeS/BHK2016/blob/master/OME_RDF_BH2016-Wrapup.pdf

## Objectives
* Development of ontology that describes microscopy (meta)data including scanning electron microscope (SEM) data 
* Support for existing image data framework such as OME data model which is a de facto standard microscopy image metadata  schema.

## Background
* The team of RIKEN CLST-JEOL Collaboration Center aims to develop 4D super multi-modal imaging technology combining molecular imaging to observe organ and living body, and optical/electron microscopy to analyze tissue, cell and organelle.
* The team utilizes a scanning electron microscopy of JEOL to produce an big data of microstructure-imaging for mammalian multi-tissues.
* The use of microstructure-imaging data are very interesting for medical biology and computer science.  
* [RIKEN CLST-JEOL Collaboration Center](http://www.clst.riken.jp/en/science/labs/collabo/)
* [JEOL](http://www.jeol.co.jp/en/)

## Tasks
* Translate the OME data model described in XML into RDF
* Add new vocabularies for electron microscopy experiments and images as an extension of RDF version of OME data model
* Create a prototype database of electron microscopy image data obtained using RIKEN MetaDatabase

## Ontology design
* The Open Microscopy Environment (OME), the Ontology for Biomedical Investigations (OBI) and the Cellular Microscopy Phenotype Ontology (CMPO) can be used.

## References
* The Open Microscopy Environment (OME)   http://www.openmicroscopy.org/site
* RIKEN MetaDatabase   http://metadb.riken.jp/ 

## Achievement
* XML-based OME (Open Microscopy Environment) data model into RDF/OWL
* Newly defined the ontologies of physical wave, electron microscopy, microscope imaging conditions, and bio-samples.
* Integration of our microscopy database and ontology with bio-resource database from RIKEN BRC. 