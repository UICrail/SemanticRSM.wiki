# No rules! no rules?
First thing: there are no modelling rules. To a large extent, modelling (i.e. representing reality using some formal language) is and remains an art. Art rests on techniques and, significantly, the greek word for "art" is "τέχνη". Using a formal language in a proper way is one technique in our case. Art also rests on conventions or traditions so as to remain accessible to some public, and of course on inspiration.

Many tasks can be automated using models, e.g. data conversion or system simulation. But setting up a model is not easily automated; even IA does not go that far, as of today. Even if it went there, "elegance" is and remain important, so is "understandability". All these are human criteria that are hard to express formally.

Of course, the syntax and semantics of the formal language must be observed. These however are language rules, not modelling rules.

If you need to take a break after this sententious introduction, look up ["no guru, no teacher, no method"](https://www.youtube.com/watch?v=E8Cnh7uD0b4), Van Morrison's best studio album, maybe. At least you should enjoy the title.

Less recreational is the [[Tough modelling choices]] page, illustrating some cases where personal choices have to be made.

# Purpose of guidelines and conventions
We can express some guidelines (for easier production) and conventions (for easier consumption).

The conventions and guidelines below are expected to serve the development of the revised RSM vocabulary, also considering its other vocabularies, and including evolutions of the ERA (RINF) vocabulary. They cannot be considered final.
* Primary goal is to define vocabularies following RDF/OWL conventions and best practice.
* Secondary goal is to ease the illustration of the vocabulary elements using UML class diagrams.

# Model structure (UML) / Vocabulary contents (RDF)
## Abstract classes (UML) / Taxonomies (RDF)
There are no abstract classes in RDF, as any individual of a subclass is also an individual of the "abstract" superclass.

UML models use "abstract" classes to set up a taxonomy of concepts, contributing to maintainability. The equivalent construct, in RDF, would be abstract classes as union of disjoint subclasses.

## Packaging (UML) / Linked vocabularies (RDF)
Packaging is a commodity in UML, but not part of RDF primitives. The equivalent to packaging in RDF would be the use several, linked vocabularies. The purpose would be the same as in UML modelling: high coherence (a vocabulary should have a narrow purpose); low dependency on other vocabularies. As is the case with taxonomies, the aim is to ease the understanding and usage of the vocabularies, and to facilitate their maintenance (versioning, expansion...).

In the present case, which is the experimental development of the model, we prefer to keep all classes in a single vocabulary, and postpone any packaging decision (vocabulary split). The envisaged split should however be documented in some way, and reflected in the UML representation in order to prepare decision-making.

As we cannot generally assume that subclasses will be contained in the same package as their superclass (from UML modelling experience), we will abstain from having packages as superclasses (in RDF). Instead, we may use an annotation property.

Annotation properties are disregarded by reasoners, so packaging will not be "inherited" by subclasses.

## Property sets
Properties are often expressed together, e.g. "longitude and latitude (and possibly altitude)", or "length, width, height", or "empty mass and laden mass". Sometimes they would only become usable as a collection, such as "personal details" that include first and last name, date of birth, nationality, ...: using just first and last name does not allow reliable identification of a person.

Property sets often evoke an unnamed feature; for instance, "mass" and "volume" belong together as they feature a "physical body". Or "owner" and "value" may feature an "asset", in the economic sense.

Grouping properties into property sets is therefore an option. In UML models, property sets are commonly encoded as attributes in a class. The IFC (industry Foundation Classes) publish classes and property sets separately.

In the context of RDF, properties are first class objects that should be defined _once_ and then used by many different classes, which is a plus. Grouping properties into property sets is less intuitive, but just as simple.

See dedicated page: [[Property sets]]

## Constraints (UML RDF/OWL/SHACL)
In UML, the source models are in general unconstrained: multiplicity constraints are present, but others not or at least not formally, OCL seldom being used.

On the RDF side, we expect SHACL to be used for any contingent constraint (if it exists, in the context of a particular project, context, or implementation). In particular, multiplicities should be expressed using OWL restrictions if semantically relevant, or on the SHACL side if not.

# Class and association role (UML) / property (RDF) naming
## Capitals
Following RDF practice, class names (identifiers or labels) have an initial capital, while property names start with lower case.
## Property naming
### Reflecting the association target (UML)/ range (RDF)
For the sake of readability, property names should end with the range name whenever the range is a single class (not a union). This is consistent with the recommendation of defining superclasses whenever they are conceptually clear, rather than using union classes.
### Plurals
Following RDF practice, but opposite current UML models of RSM, property names always use the singular even if the range multiplicity may exceeds 1.

The same holds true for attributes (UML) expressed as data properties (RDF).