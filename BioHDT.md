`#biohdt` on Slack.

## Objectives

* Improve the quality, usability, and performance of tooling for creating HDT files.
* Remove blockers for Bio2RDF, EBI RDF, PubChemRDF, etc. dataset conversions into HDT.

## Tasks

*If you want to work on a task, please add your name next to it here to avoid duplication of effort:*

* Create new implementation in Elixir (Raoul, Arto): https://bitbucket.org/biohack16/hdt-ex
* Improve performance of C++ implementation (Arto): https://github.com/rdfhdt/hdt-cpp
  * https://groups.google.com/d/msg/biohdt/pK8dlTjvBkk/eGJ9SgOICAAJ
  * https://groups.google.com/d/msg/biohdt/Vx1X8Y_CBhw/eGMc6erWCAAJ
* Fix blockers with C++ implementation (Arto, Gang): https://github.com/rdfhdt/hdt-cpp
* Fix issues with Java implementation: https://github.com/rdfhdt/hdt-java
  * [#3: Add support for named graphs](https://github.com/rdfhdt/hdt-java/issues/3)
  * [#4: Add support for more RDF formats in Fuseki ](https://github.com/rdfhdt/hdt-java/issues/4) (Motoshige)
* Fix open usability and miscellaneous issues in HDT implementations

## Mailing List

* https://groups.google.com/forum/#!forum/biohdt
* https://groups.google.com/d/msg/biohdt/DzFkSfj-0CY/1Rx7pZ2VKwAJ

## References

* http://www.rdfhdt.org/
* https://github.com/rdfhdt

## Participants

* [Arto Bendiken](https://github.com/bendiken) (`@arto` on Slack)
  * Working on fixing issues in the HDT C++ implementation.
  * Working on the Elixir implementation.
* Alexander Garcia (`@alexgarciac` on Slack)
* Evan Bolton (`@bolton` on Slack)
* Michel Dumontier (`@michel` on Slack)
* Raoul Bonnal (`@helios` on Slack)
  * Working on the HDT Elixir implementation.
* Simon Jupp (`@simonjupp` on Slack)
* Toshiaki Katayama
* Atsuko Yamaguchi (`@atsuko` on Slack)
* Issaku Yamada (`@issaku` on Slack)
* Nobu Aoki (`@aokinobu` on Slack)
* Akira Kinjo (`@akinjo` on Slack)
* Motoshige Takagi (`@moto` on Slack)
  * Working on fixing issues in the HDT Java implementation.
* Gang Fu (remotely)
  * Working on fixing issues in the HDT C++ implementation.
