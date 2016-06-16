# Unsupervised feature learning over Linked Open Data

## Aim

The aim is to test applying some unsupervised feature learning methods to RDF and OWL data.

## Participants
Michel Dumontier, Nuria, Tazro, Akira Kinjo,Hiroshi, Andrea Splendiani, Nobu Aoki, Atsuko, Motoshige Takagi, Kotone Itaya, Lillian, Nori, Rob, Shuichi Kawashima


## Results

* We tested the [http://arxiv.org/pdf/1403.6652v2.pdf](DeepWalk) method ([https://github.com/phanein/deepwalk](code) which learns embeddings of nodes in directed or undirected graphs.
* Use a part of Bio2RDF consisting of human PPIs and GO annotations
* Fully infer GO annotations over the GO structure and add to the graph
* Convert to DeepWalk input format (adjacency list, ignoring edge labels, numeric identifiers for all nodes) and train
* Output: embeddings for each node (vector of size N)
* To test if something useful has been learned, label each node with "GO" or "PROTEIN" (depending on whether it's a protein or GO node), import in Weka, train logistic regression classifier; result: F-measure 0.94
* Then get gene-disease associations from DisGeNet for all proteins, train classifier for "prostate cancer"; result: F-measure 0.6 (not random, but not great)
* Generated a co-expression network (Akira)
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

# Semantic Haiku

Based on last year's Semantic Haiku project, implemented a Twitter bot that crawls SPARQL endpoints for haikus and posts them to Twitter.