## Wrap-up (intermediate)
- Creating E-Cell model objects with Uniprot RDF + Reactome RDF + SPARQLWrapper https://github.com/ecell/ecell4/issues/87
- Currently I just created the protein objects and it's still far from model, but the code is short and simple thanks to SPARQL.

## Wrap-up (overall)
This figure shows our goal (mainly) with RDF for our biochemical simulation platform [E-Cell](https://github.com/ecell/ecell4/)


![Our goal using RDF datasource](https://raw.githubusercontent.com/kozo2/bh16/master/bh16%20E-Cell%20(5).png)


- Our goal is creating a support system for modeling.
- This system allow modelers to select and combine DataSource freely.
  - And help modelers to create preliminary model.
- I implemented some RDF DataSource classes for E-Cell.

### What I coded for E-Cell DataSouce 
* Most fundamental (E-Cell) model is composed of “**reactants**”, “**products**”, and “**the reaction rate** (we call it 'k' for short)”
  * First I wrote a Python class [ReactomeDatasource](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L4-L58) to get such reaction info for Yeast
  * Our current target is E.coli but Reactome does NOT have E.coli pathway, so I used [Yeast](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L103-L104) instead.
  * [PathwayCommons SPARQL endpoint](http://rdf.pathwaycommons.org/sparql/) is another choice, but PathwayCommons currently limits their target [only human](http://www.pathwaycommons.org/archives/PC2/v8/datasources.txt), so I did NOT write PathwaycommonsDatasource for now.
  * In many cases, k is not easy to define. I skipped to get this value from DataSource.
  * Reactome RDF has bugs for some reactions so I had no choice but to [pass such reactions](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L46-L57) . See https://twitter.com/kozo2/status/742970590001299456 https://twitter.com/kozo2/status/742973055929098244
  * I also wrote a class [UniprotDatasource](https://github.com/ecell/ecell4/blob/datasource/python/lib/ecell4/extra/rdfdatasource.py#L60-L96) . But this just get all Uniprot IDs and its gene names for a NCBI Taxonomy ID argument. I have not put this to practical use yet...

### Rule-based modeling
I could NOT touch Rule-based modeling during this hackathon, but...
- Rule-based modeling is used to handle the combinatorial complexity in signal transduction networks.
  - For example, binding-unbinding reaction that depends on phosphorylated-unphosphorylated state.
  - Multi phosphorylated domains cause a combinatorial explosion for such reactions.
  - Rule-based model indirectly specify such domain, and computationaly generate the combination.
- RDF datasource may help to create such rule-based model automatically.
  - Uniprot has domain info and functional info to create such rules, like http://www.uniprot.org/uniprot/P16892
  - And Uniprot RDF has [Binding_Site_Annotation class](http://www.uniprot.org/core/Binding_Site_Annotation), but it is difficult to create **Rule** just from this classification.
  - So still needs the help of language-understanding software like click-chan, or other datasource ([phosphositeplus biopax](http://www.phosphosite.org/staticDownloads.action) might be useful).
- There is an ontology for describing rule-based model [RBMO](https://github.com/rulebased/rbmo/)
  - But there was no time to annotate my model with this RBMO...

### Conclusion
- Wrote RDF datasource code for Reactome and Uniprot.
  - short and simple, free from parsing
- But pathway RDF is still undeveloped.
  - Reactome RDF is too old (RDF: ver49, The latest Reactome: ver56)
  - Reactome pathways are limited for some organisms
  - PathwayCommons pathways has rich info but those are limited only for human
  - expect wikipathways RDF, or create pathways in wikidata?
- Auto creation or annotation for Rule-based modeling is difficult for now.
  - needs more integration or click-chan.