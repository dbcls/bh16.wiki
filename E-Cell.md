## Wrap-up (intermediate)
- Creating E-Cell model objects with Uniprot RDF + Reactome RDF + SPARQLWrapper https://github.com/ecell/ecell4/issues/87
- Currently I just created the protein objects and it's still far from model, but the code is short and simple thanks to SPARQL.

## Wrap-up (overall)
This figure shows our goal (mainly) using RDF for our biochemical simulation platform [E-Cell](https://github.com/ecell/ecell4/)


![Our goal using RDF datasource](https://raw.githubusercontent.com/kozo2/bh16/master/bh16%20E-Cell%20(5).png)


- Our goal is creating a support system for modeling.
- This system allow modelers to select and combine DataSource freely.
- And help modelers to create preliminary model.

### Why we need DataSource (with RDF)
* A lot of systems biologists manually assemble their model (a time-consuming task...)
  * At least the past E-Cell models were ..., the past E-Cell does not have a system to support such task...
  * The need for a system to integrate multiple data source with in a rational way
* I worked on connecting such multiple datasource and simulation model
  * I call the connection layer class “E-Cell DataSource”

### What is need for E-Cell DataSouce 
* Most fundamental (E-Cell) model is composed of “reactants”, “products”, and “the reaction rate (k)”
  * First I wrote a class [ReactomeDatasource](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L4-L58) to get these info for Yeast
  * Our current target is E.coli but Reactome does NOT have E.coli pathway, so I used [Yeast](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L103-L104) for now.
  * In many cases, k is not easy to define. I skipped to get this value from DataSource.
  * Reactome RDF has bugs for some reactions so I had no choice but to [pass such reactions](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L46-L57)


### TMP
* RDF free us from complicated flatfile parse scripts
  * 