## Motivation

I have been developing the Growth Medium Ontology which consists of a set of ontology classes for ingredients used for microbial growth media. By using GMO, a medium composition can be written in RDF but the preparation process of the medium can't because GMO doesn't provide any ontology class and property for describing preparation processes of media so far. If EPL can be used to describe a throughout process to preparing a growth medium (and it can be automatically serialized into RDF) it would be great help to develop RDF data of media recipes.

### Member

Shuichi Kawashima

### References

[EPL:Experimental Protocol Language](https://gist.github.com/inutano/163c924aec6394782cb50e54c6721bf1)

## Day 1 and 2

For a test case, I described LB medium recipes in EPL.

[LB medium](https://gist.github.com/skwsm/0345ff2f249a065876c70975c4e020a9)

### Question

* Is there any guideline how to split an experimental procedure into steps and processes.
* Should detail information of a **process** be written in the label of the process?
* Is it allowed to write explanatory string (e.g. *enough time to cool* or *only the quantity needed to make a total of 1 liter*) for a value of keyword **time** or **volume** (which seem to expect a number with a unit) ?
* How to describe a resource URI for a value of an **input**?
  * label is good for its readability but ambiguous especially when serializing EPL text into RDF.




