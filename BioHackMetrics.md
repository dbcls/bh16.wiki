A Perl script that accesses Google Scholar and EU PMC to find papers that match the keyword "biohackathon" (both resources do full text indexing, as far as I can tell).  The script uses my modified version of [My::Google::Scholar](https://github.com/markwilkinson/google-scholar-perl) to access Google Scholar, and the [Europe PMC REST API](https://europepmc.org/RestfulWebService).  With papers discovered in Google Scholar, it attempts to retrieve the web page for the paper, and scrapes it for the most likely DOI for that paper; if it cannot find the DOI, it retrieves the PDF of the paper and scrapes that PDF for the most likely DOI.  From PMC, the DOI is part of the returned record, so it is easier.  It then creates a non-redundant list of DOIs.

Document with all discovered citations:  [Citations List](https://docs.google.com/document/d/1_jmO5eS9jPl18tg-SmQqh2qhb8eH5Ida14EaHNPBli0/edit?usp=sharing)

*  43 papers/documents that discuss the BioHackathon 
*  31 of those have DOIs, 
*  30 DOIs resolved to CrossRef metadata, and these were added to a [mendeley group](https://www.mendeley.com/groups/8878561/biohackathon-citations/papers).