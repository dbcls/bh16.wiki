## What we did for SPARQL Builder project
### Discussion
* How to generate SBM(SPARQL Builder Metadata) efficiently 
** SBM: metadata for SPARQL endpoint including a list of classes, a list of properties, a list of class-class relations, and their statistical values (i.e. #triples)
** We found that the most time-consuming part of the program to obtaion SBM is the procedure to generate a list of class-class relations by some experiment.
** By detailed investigation, we see that the numbers of combinations of classes are very large for some properties. For example,
*** SPARQL endpoint: http://www.ebi.ac.uk/rdf/services/biosamples/sparql
*** propery: http://rdf.ebi.ac.uk/terms/biosd/has-sample-attribute
*** The number of types for subjects with the property: 3
*** The number of types for objects with the property: 12445

