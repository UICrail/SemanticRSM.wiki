# Representation of enumerations in RDF/OWL

## Possible variants, from observed practice:

1. define an enumeration as an ordinary class X, or as a subclass of schema:Enumeration.
2. define members as individuals of X (no variants).
3. label the members with, or without, prefixing the label by the class name (to avoid confusions in the eyes of human readers)
4. URIs of members can be prefixed by the class identifier : <base_URI>/<enum class name>#<enum class member name> in order to avoid collisions

## Discussion

### About 1., using schema.org

We would encourage to use schema:Enumeration for the sake of clarity (no need to comment about the fact that it is an enumeration). On the other hand, the many enumeration subtypes proposed by schema.org are not relevant here.

### About 2., ordering or numbering of members

Ordering or numbering of members, which is possible in UML but not strictly needed in our case, would require a more complex representation.

### About 3., labels

Prefixing the labels with the enum class name is heavy and should be avoided when the context provides enough clarity to the human reader.

### About 4., prefixes in URIs

Avoiding the risk of naming collisions is desirable in any case.

