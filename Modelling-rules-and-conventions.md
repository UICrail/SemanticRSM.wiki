# Foreword
The conventions and rules below are expected to serve the development of the revised RSM vocabulary underpinning a possible version of the ERA (RINF) vocabulary. They cannot be considered final.
* Primary goal is to obtain vocabularies following RDF conventions and best practice.
* Secondary goal is to ease the illustration of the vocabulary elements by UML class diagrams.

# Model structure (UML) / Vocabulary contents (RDF)
## Abstract classes (UML) / Taxonomies (RDF)
There are no abstract classes in RDF, as any individual of a subclass is also an individual of the "abstract" superclass.

The model uses "abstract" classes to set up a taxonomy of concepts, contributing to maintainability.
## Packaging (UML) / Linked vocabularies (RDF)
Packaging is a commodity in UML, but not part of RDF primitives. RDF would rather use linked vocabularies. In the present case, in order to simplify the experimental development of the model, we prefer to keep all classes in a single vocabulary, and postpone any decision of packaging (vocabulary split). The split should however be documented in some way, and reflected in the UML representation in order to prepare decision-making.

As we cannot generally assume that subclasses will be contained in the same package as their superclass (from UML modelling experience), we will abstain from having packages as superclasses (in RDF). Instead, we use an annotation property, subproperty of rdfs:comment.

Annotation properties are disregarded by reasoners, so packaging will not be "inherited" by subclasses.
# Class and association role (UML) / property (RDF) naming
## Capitals
Following RDF practice, class names (identifiers or labels) have an initial capital, while property names start with lower case.
## Property naming
### Reflecting the association target (UML)/ range (RDF)
For the sake of readability, property names should end with the range name whenever the range is a single class (not a union). This is consistent with the recommendation of defining superclasses whenever they are conceptually clear, rather than using union classes.
### Plurals
Following RDF practice, but opposite current UML models of RSM, property names always use the singular even if the range multiplicity exceeds 1.

The same holds true for attributes (UML) expressed as data properties (RDF).