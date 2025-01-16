# Purpose
This page illustrates some pitfalls in using OWL2. Some are due to subtle differences between more familiar UML Class Diagrams and the seemingly matching OWL2 concepts.

# Representing enumerations

See page: [Enumerations](https://github.com/UICrail/SemanticRSM/wiki/Enumerations).

# Representing lists and sequences

Sequence is understood as an ordered list.

## rdf:Seq

The historic rdf:Seq construct should be (and actually, is) avoided for several reasons:
* the order is suggested by rdf:_1, rdf:_2, ... rather than enforced;
* writing queries is tricky, as there are as many distinct properties rdf:_n as there are elements in the sequence;
* sequences cannot be closed explicitly.

## rdf:List

RDF collections (using rdf:first, rdf:rest, and rdf:nil) rest on the linked list paradigm, which has none of the issues quoted above and is well-understood (see for instance LISP cons, car, cdr). Here is an example of a closed, 2-element list:

```
:myList a rdf:List ;
        rdf:first :item1 ;
        rdf:rest [ rdf:first :item2 ;
                   rdf:rest rdf:nil ] .
```
However, rdf:List is used in RDF serialisation of OWL. Using rdf:List also for domain knowledge description is discouraged, since it may result in breaching the chosen OWL profile (e.g. resulting in OWL2 Full instead of OWL2 DL, with undesirable consequences on processing time).

## List ontology

A List ontology is published by Pieter Pauwels and Walter Terkaj under [this link](https://pi.pauwel.be/evoc/list_W3ID/20151211/index.html). It is based on previous works by Drummond & al., 2006.

While also relying on the linked list paradigm, the List ontology does not represent a List as a container of linked items (unlike rdf:List, above). It reverses the perspective by giving direct access to list items, and attaching contents to the items.

This ontology is used by IfcOwl and therefore has our preference, as long as there is no strong need for a "container".

## CO ontology.

(a more general list ontology, also based on Drummond's seminal works - to be completed)

# Functional properties vs. restrictions

A property (data-, or object-) is functional means that, for each individual X in its domain, it has at most one object (i.e. there can be at most one instance of the property with subject X).

This characteristic is independent of context.

It is equivalent to a 0..1 multiplicity restriction applying to the whole domain. Multiplicity restrictions can however be more specific (e.g. exactly one) or apply to only a part of the domain (e.g. a particular class or subclass in the domain).

# Understanding subproperties and their characteristics
## Misunderstanding "inheritance", and its dire consequences
A common misunderstanding, especially for users with an object-oriented-programming or UML background, is that "sub-" (as in subclass or subproperty) means inheritance, i.e. any individual in a subclass (or subproperty) shares the same "features" that are common to the individuals of its superclass or -property.

This is not true in RDF/OWL, "not" in the sense of "not always". In the following, we deal with property characteristics in the sense of OWL ("functional", "reverse functional", "reflexive", "irreflexive", "symmetric", "antisymmetric", "transitive"), and especially transitivity.

## Subclasses and subproperties in OWL evoke "inheritance", but this is misleading.

Fundamentally, RDF classes are sets types rather than types. If x is an individual of class B and B is a subclass of A, then x is an individual of class A. In UML, the situation would be different, since an instance of B is not an instance of its superclass A. This relates to the fact that classes are types, in most object-oriented languages, with rare exceptions (Oberon, and maybe Rust, to name a more recent language, although its object orientation is less clear).

A case where "inheritance" is confirmed is "being in the domain of a property". If class A is the domain of property p (with range C), and B is a subclass of A, then B is a subset of the domain of p. If some_b is an individual of B，we can state <<:some_b :p :some_c>> and this is consistent with our ontology: this statement may hold true because some_b is also an individual of A which includes B. This is consistent with our intuitive understanding of "inheritance".

The same observation can be continued with properties. The extension of property p is the set of pairs (x, y) that satisfy p(x, y) or <<:x :p :y>>, these being two equivalent notations. Property p' is a subproperty of p if and only if every pair (x,y) that satisfies p'(x,y) also satisfies p(x,y).

## Property characteristics are not "inherited"

This is what you may read in the RDF/OWL documentation, and here is the reason why.

Assume a sequence of numbers 1, 2, 3, 4. Assume a property hasNext: hasNext(1,2), hasNext(2,3), hasNext(3,4). Property hasNext is not transitive, because although hasNext(1,2) and hasNext(2,3), it is not true that hasNext(1,3).

For expressing the fact that 3 comes after 1, let us defined a property comesBefore. So comesBefore(1,3), etc. Whenever hasNext(x,y) holds, comesBefore(x,y) also holds. Consequently, hasNext is a subproperty of comesBefore.

Property comesBefore is obvioulsy transitive. Subproperty hasNext is not. This is why "transitive" is called a "characteristic" of a property in OWL, not a "property of a property" (where one would expect some sort of "inheritance").

## No contradiction

The example above (a strictly ordered sequence of integers) is too simple, in the sense that if hasNext(a,b) and hasNext(b,c), hasNext(a,c) _never_ holds (assuming a, b, c to be distinct). A less simple, and more common, case would be a property P where there exists _at least one_ case where P(a,b) and P(b,c) and not P(a,c). P would be "not transitive". But property P can be generalized to a distinct property Q such that if P(a,b), then Q(a,b) (so P is indeed a subproperty of Q), while Q has additional property values such that if P(a,b) and P(b,c), then:
* Q(a,b) and Q(b,c), a consequence of the subproperty relationship between P and Q, and
* Q(a,c), a consequence of Q being defined as transitive.

Q is said to be the transitive closure of P, i.e. its extension is the extension of P, plus all new facts Q(x,y) that can be inferred from its transitive characteristic.