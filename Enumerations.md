# Representation of enumerations in RDF/OWL

## Possible variants, from observed practice:

1. define an enumeration as an ordinary class X, or as a subclass of schema:Enumeration.
2. define members as individuals of type X, or of type owl:NamedIndividual
3. label the members with, or without, prefixing the label by the class name (to avoid confusions in the eyes of human readers)
4. URIs of members can be prefixed by the class identifier : <base_URI>/<enum class name>#<enum class member name> in order to avoid collisions
5. leave the members of the enumeration as an unordered collection, or assign them an order and (possibly) a ranking number
6. define the enumeration as an individual of class skos:Collection, and its items as individuals of class skos:Member

## Discussion

### About 1., using schema.org

We would encourage to use schema:Enumeration for the sake of clarity (no need to comment about the fact that it is an enumeration). On the other hand, the many enumeration subtypes proposed by schema.org are not relevant here.

### About 2., class instances or named individuals

OWL allows to restrict the members of an enumeration in the following way:

`:Color rdf:type owl:Class ;`

`       owl:oneOf ( :Red :Green :Blue ) .`

`:Red rdf:type owl:NamedIndividual .`

`:Green rdf:type owl:NamedIndividual .`

`:Blue rdf:type owl:NamedIndividual .`

Such representation closes the member list, which may be desirable. Downside is, the use of nominals can impact reasoner performance negatively.

If the enumeration members are strings or numbers, owl:equivalentDatatype may be used:

`:ColorValue rdf:type rdfs:Datatype ;`

`    owl:equivalentDatatype [ `

`        rdf:type rdfs:Datatype ;`

`        owl:oneOf ( "red"^^xsd:string "green"^^xsd:string "blue"^^xsd:string )`

`    ] .`

### About 3., labels

Prefixing the labels with the enum class name is heavy and should be avoided when the context provides enough clarity to the human reader.

### About 4., prefixes in URIs

Avoiding the risk of naming collisions is desirable in any case.

### About 5., ordering or numbering of members

Ordering or numbering of members, which is possible in UML but not strictly needed in our case, would require a more complex representation.

### About 6., using skos:Collection and skos:Member

Example: StandardUnitsCollection in ISO 19103 Measure Types ontology.

StandardUnitsCollection is a skos:Collection; StandardUnits is a skos:ConceptScheme; metre (for example) is a skos:Concept and an individual of StandardUnits with the annotation skos:inScheme :StandardUnits (suggesting that it also could be part of other schemes). Finally, StandardUnitsCollection has annotations such as skos:member skos:metre, this establishing the link between the units collection and the units.

Please note that skos:ConceptScheme and skos:Collection are disjoint. For more information, see (the original skos documentation)[https://www.w3.org/TR/skos-reference/#collections].





