# EDDY 3.6 ff.
From February 2025, ontology edition was moved to the graphical environment EDDY 3.6 (current: 3.7). This actively maintained open source software allows an ontology to be designed using a graphical interface and made exported as RDF/OWL files. The underlying graphical language, GRAPHOL, is somewhat similar to the W3C standard UML profile for ontologies (ODM). GRAPHOL supports the complete OWL2 syntax.

See [the EDDY GitHub](https://github.com/obdasystems/eddy).

# Protégé
## Version
Protégé Desktop, version 5.5 was used.
## Reasoner
The reasoners are those included as Protégé plugins. Only Pellet seems to work fully satisfactorily.

HermiT chokes on _some_ user-defined data types, such as floating point data type restrictions, despite it being an OWL2 DL reasoner, like Pellet.

# PROLOG
Currently using SWI PROLOG.
VS Code + New VSC PROLOG plugin work satisfactorily.