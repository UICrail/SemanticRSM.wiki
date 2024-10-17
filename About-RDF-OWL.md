# Precautions of use
## Understanding subproperties and their characteristics
### Misunderstanding "inheritance"
A common misunderstanding, especially for users with an object-oriented-programming or UML background, is that "sub-" (as in subclass or subproperty) means inheritance, i.e. any individual in a subclass (or subproperty) shares the same "features" that are common to the individuals of its superclass or -property.

This is not true in RDF/OWL, "not" in the sense of "not always".

### subclasses and subpoperties in OWL

A case where "inheritance" is confirmed is "being in the domain of a property". If class A is the domain of property p (with range C), and B is a subclass of A, then B is a subset of the domain of p. If some_b is an individual of B，we can state <<:some_b :p :some_c>> and this is consistent with our ontology: this statement may hold true because some_b is also an individual of A which includes B. This is consistent with our intuitive understanding of "inheritance".

The same observation can be continued with properties. The extension of property p is the set of pairs (x, y) that satisfy p(x, y) or <<:x :p :y>>, these being two equivalent notations. Property p' is a subproperty of p if and only if every pair (x,y) that satisfies p'(x,y) also satisfies p(x,y).

### Property characteristics are not "inherited"

