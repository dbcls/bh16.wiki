# Unsupervised feature learning over Linked Open Data

## Aim

The aim is to test applying some unsupervised feature learning methods to RDF and OWL data.

## Participants
Michel Dumontier, Nuria, Tazro, Akira Kinjo, Nobu Aoki, Atsuko, Motoshige Takagi, Kotone Itaya, Nori, Shuichi Kawashima, Rob

## Results

* We tested the [http://arxiv.org/pdf/1403.6652v2.pdf](DeepWalk) method ([https://github.com/phanein/deepwalk](code) which learns embeddings of nodes in directed or undirected graphs.
* Use a part of Bio2RDF consisting of human PPIs and GO annotations
* Generated a co-expression network and added to dataset (Akira)
* Fully infer GO annotations over the GO structure and add to the graph (see comment later)
* Convert to DeepWalk input format (adjacency list, ignoring edge labels, numeric identifiers for all nodes) and train
  * reified edge labels to distinguish edges
* Output: embeddings for each node (vector of size N)
* To test if something useful has been learned, label each node with "GO" or "PROTEIN" (depending on whether it's a protein or GO node), import in Weka, train logistic regression classifier; result: F-measure 0.94
* Then get gene-phenotype associations from HPO for all proteins, train classifier for "neoplasm"; result: F-measure 0.77, ROCAUC 0.862
* Baseline to beat for predicting HPO (from Karin's paper http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4722686/): 0.64 (but averaged for all of HPO)
  * **20% improvement over baseline**

* Some code to automate this available at https://github.com/bio-ontology-research-group/walking-rdf-and-owl; classify a dataset using Elk, read RDF and generate graph; reproduce edge labels through reification; encode directedness or undirectness of edges in the graph structure
* Generated an expressed genes in disease samples and disease network (Shuichi Kawashima)

## Next steps

* test code and performance with edge labels included
* test inclusion of co-expression network
* document code and apply to larger datasets (DisGeNet, UniProt, etc.)

## Discussion points

* Need more and better use cases
* OWL classification and inference fails in many RDF datasets due to mixing of instances and classes. Consider: 
~~~~
<https://decipher.sanger.ac.uk/syndrome/43>
      a       ncit:C7057 ;
      sio:SIO_001279 <http://purl.obolibrary.org/obo/HP_0000750> , <http://purl.obolibrary.org/obo/HP_0001249> , <http://purl.obolibrary.org/obo/HP_0000736> .

<http://purl.obolibrary.org/obo/HP_0000750>
      a       rdfs:Class .
~~~~
For an OWL reasoner, and using the semantics of the RDFS and OWL vocabulary, http://purl.obolibrary.org/obo/HP_0000750 becomes an _instance_ in the first case, and will be a _class_ in the second. Formally, they will become completely _different_ entities (that just happen to have the same IRI). All inferences are lost.

A better way to represent this is:
~~~~
<https://decipher.sanger.ac.uk/syndrome/43>
      a       ncit:C7057 ;
      sio:SIO_001279 <http://purl.obolibrary.org/obo/HP_0000750_instance> , <http://purl.obolibrary.org/obo/HP_0001249_instance> , <http://purl.obolibrary.org/obo/HP_0000736_instance> .

<http://purl.obolibrary.org/obo/HP_0000750_instance>
      a      <http://purl.obolibrary.org/obo/HP_0000750> .

<http://purl.obolibrary.org/obo/HP_0000750>
      a       rdfs:Class .

~~~~

# Semantic Haiku

Based on last year's Semantic Haiku project, implemented a Twitter bot that crawls SPARQL endpoints for haikus and posts them to Twitter.