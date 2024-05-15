# Purpose
Property sets are commonly used in IFC (Industry Foundation Classes, by buildingSMART International; see [IFC documentation](https://ifc43-docs.standards.buildingsmart.org/)). As the name suggests, a property set is a set of properties that are usually expressed together, and may apply to very different objects. Fictitious example (not in IFC): property set "spatial dimensions of box-like objects", that may comprize length, height, width, and volume as a derived property.

Property sets can be represented, in UML, by attributes grouped into a class.

In RDF, the "natural" representation of property sets may appear counter-intuitive, although it is a simple derivative of the representation of a single property.

# Not to be confused: properties, and values of properties

Property Set should not be confused with a set of _values_ (of the one or more properties), such as a "sample set". In loose speech, "value" is often omitted, e.g. "what is the length of that locomotive?" actually means "what is the value of the length of that locomotive?", and even "what is the value and the unit of the length over buffer of that locomotive?" which would be more explicit - see [[Properties and their values]].

At class level, "locomotives have a length" only means "class LOCOMOTIVE is in the domain of property LENGTH" and does not say a thing about values. Then, we can look up LENGTH and read that the range of LENGTH, i.e. the set of admissible values, is a non-negative real number.

We may even hope that it will be possible to look up the unit in which the length is expressed, otherwise LENGTH is meaningless to an engineer. Depending on circumstances, we may even wish to get a confidence interval, because the common assumption that "all displayed digits must be significant" is an illusion fueled by decades of pocket calculators and double precision computation.

# For legibility and understandability...
In the text, we use all-caps for class names: LOCOMOTIVE is the class of all locomotives. Locomotive, or "a locomotive", or "a particular locomotive", in lower case, all mean the same, namely an individual (RDF term) or element (set theoretical term) or instance (OOP term) of class LOCOMOTIVE. In figures, we follow the usual conventions: Initial capital for classes, camel case for attributes or properties.

Set theory, ontologies (and the RDF framework), and object-oriented programming use different terms for _nearly_ identical concepts, as you see above, but also identical terms (class...) for different concepts. The reader will be warned only when confusions can be misleading.

# The most common situation: property sets characterizing an abstraction

Let us define PHYSICAL_OBJECT, the class of all physical objects: anything tangible that exists in the real world, that can be manipulated as a whole, on which a force can be exerted, that you can dump into a pond wondering whether it's gonna float, etc. Any physical object has a mass and a volume. Mass and volume can be defined as properties applying to all physical objects.

```mermaid
---
title: Physical object (UML)
---
classDiagram
    class Physical_object
    Physical_object : +float mass
    Physical_object : +float volume
```

In RDF/OWL formalism, mass and volume are datatype properties: they associate an individual with a value of the property, expressed as a number, or a string, or a boolean, etc. Each physical object x has a property "mass" that associates object x with the _value_ of its mass. "The" value may depend on time, on observers, may be fraught with uncertainties, etc. but that is another story: it is told under [[Properties and their values]].

For any property, the set of possible values is called "range", and the set of objects on which the property is defined is called "domain", in RDF parlance.

```mermaid
---
title: Physical object (RDF/OWL)
---
classDiagram
    class Physical_object
    class float
    Physical_object --> float: mass
    Physical_object --> float: volume
```

By defining the class PHYSICAL_OBJECT, you have implicitly defined a property set "properties of physical objects", namely the set of properties, the domain of which is PHYSICAL_OBJECT. Obviously, that property set, although clearly defined, cannot be known exhaustively. Different users may be interested in the temperature of a physical object, its color, its kinetic energy, etc., so agreeing on the property set extension (its contents) is a matter of convention.

# Abstractions are useful

Defining PHYSICAL_OBJECT as a superclass (superset) of, say, LOCOMOTIVE, AXLE, RAIL, DOOR, CONTAINER, ... may seem superfluous: these things have little in common. They are managed by different companies. They serve different purposes. However, what they have in common is their physical properties, all being physical objects. So it makes sense to define "mass" and "volume" once, applicable to physical objects. Any particular locomotive is a member of class LOCOMOTIVE (the set of all locomotives); if we assert that LOCOMOTIVE is a subclass of PHYSICAL_OBJECT, any particular locomotive becomes an element of superclass PHYSICAL_OBJECT too, and therefore has the properties "mass" and "volume".

```mermaid
---
title: Physical object and subclasses (RDF/OWL)
---
classDiagram
    class Physical_object
    class float
    Physical_object --> float: mass
    Physical_object --> float: volume
    class Locomotive
    class Axle
    class Rail
    class Door
    class Container
    Locomotive --|> Physical_object: subClass of
    Axle --|> Physical_object: subClass of
    Rail --|> Physical_object: subClass of
    Door --|> Physical_object: subClass of
    Container --|> Physical_object: subClass of
```

# Pedantic note to Object-Oriented Programmers
Ontologies are based on set theory: a class is a set. So any particular locomotive is member of two classes at least, the subclass of all locomotives and the superclass of all physical objects.

```mermaid
---
title: Locomotive instance (RDF/OWL)
---
classDiagram
    class Locomotive
    class Physical_object
    class BB 15022
    Locomotive --|> Physical_object: subClass of
    BB 15022 ..> Locomotive: instance of (asserted)
    BB 15022 ..> Physical_object: instance of (inferred)

```
The diagram says, a particular locomotive, BB 15022 that the author once had the opportunity to drive, is an element of class (set) LOCOMOTIVE, and since LOCOMOTIVE is a subset of PHYSICAL_OBJECT, the same BB15022 is also an element of class (set) PHYSICAL_OBJECT.

Besides, the BB15000 series was the [Alvis](https://thecritic.co.uk/issues/august-september-2023/a-car-for-the-connoisseur/) of locomotives: best loc of the world. One glitch per million train.km.

In OOP, things are different: classes are types rather than sets, and objects are instances of exactly one type. A locomotive is an instance of the class LOCOMOTIVE, period. Locomotive however "inherits" the properties of the superclass "physical object", by virtue of the 2nd principle of object-oriented programming. In the context of ontologies (hence first-order logic, hence set theory!), a locomotive is also a PHYSICAL_OBJECT and _has_ (not: _inherits_) the same properties as any other physical object, such as trash can or cupcake.

For reference, the UML representation of the above is optically very similar:
```mermaid
---
title: Physical object and subclasses (UML)
---
classDiagram
    class Physical_object
    Physical_object : +float mass
    Physical_object : +float volume
    class Locomotive
    class Axle
    class Rail
    class Door
    class Container
    Locomotive --|> Physical_object
    Axle --|> Physical_object
    Rail --|> Physical_object
    Door --|> Physical_object
    Container --|> Physical_object
```

Sorry for the pedantic note, but the assimilation of OOP with ontologies is _sometimes_ harmful. So please forget "inheritance" that does not exist in RDF, and think of RDF classes as being "sets and subsets". As soon as you say "inheritance", an error is looming.

# Classes do not necessarily embody concepts
You may skip this boring section.

Short version: classes, in RDF, are sets with no particular meaning, except for being building blocks of a framework. Users may give them a meaning. Long version: see below.

Classes are often used to embody higher-level concepts (höhere Begriffe, as the German mathematician and logician Gottlob Frege wrote). "Felix is a cat" defines Felix as being an instance of a class of animals called CAT, while Kitty, another CAT, may look very different from Felix. This is a first, "natural" step towards abstraction.

An ontologist will then pompously assert that CAT is a class, and Felix and Kitty are individuals (understand: elements) of class (understand: set) CAT. Zoologists will immediately object that the class is not a class but a species, and that the name of the species is felis catus, under class mammalia. Ontologists are poor zoologists for sure.

Classes, in RDF, are sets. Sets can be composed arbitrarily, such as "the set of artifacts I collected yesterday on the beach", but such a set hardly qualifies as a concept and it will be difficult to find a short, expressive name for it: the elements in the set may be pebbles, oyster shells, empty plastic bottles and jellyfish, but these only have in common the fact that I personally gathered them yesterday.

The set I gathered can however be seen as an instance of class "collection", defined by "set of homogeneous or heterogeneous stuff hoarded by a collector". Everybody understands what a collection is, even though collectors know best. So class "collection" is a set (of all possible collections) and also a concept (we know what it is even though we do not see it), while _my particular collection_ is an instance of class "collection", thus by definition a set (of stuff collected yesterday by myself), but hardly a concept (if not shown, and even if shown, you will hardly make sense of it).

In RDF and more generally in logic, it is equally valid to define a class by its _extension_ or its _intension_ (spelled with a "s"). The extension of a class is the exhaustive list of its individual elements. The intension of a class is the list of necessary and sufficient criteria for being an element of the class. If these criteria are properties, these properties are sometimes called "rigid properties" as they defined the class, and therefore can be observed for each element of the class. See [wikipedia](https://en.wikipedia.org/wiki/Extensional_and_intensional_definitions) for more details.

Properties that define the intension can also be called essential properties, while all others are accidental. For instance, color is an accidental property of locomotives. See also [this dedicated page](https://plato.stanford.edu/entries/essential-accidental/) for philosophical enlightenment.

# Property sets as classes described by their inten***s***ion _(not a typo)_

The "list of all track properties that are relevant to rolling stock compatibility" is not a higher-level concept, nor is it a "unit of thought": it is a patiently compiled, evolving list of heterogeneous properties related to gauge, clearance, power supply, axle loads, etc. that will be used to check vehicle / track compatibility. The things that these properties have in common are, they all apply to TRACK and are documented in RINF.

Still, a class PSET_COMP can be defined as "track property set relative to rolling stock compatibility" that will be the domain of all evoked properties. More precisely, PSET_COMP will be defined as the intersection of the domains of each particular, listed property.

If class TRACK is defined as a subclass of PSET_COMP, all properties applying to COMP will immediately apply to track. Of course, if there would be only one subclass TRACK, COMP would not appear very useful and both classes could be merged. In reality, PSET_COMP would also have LINE or NETWORK as subsets, because all rolling stock compatibility criteria applying to tracks can also be applied to lines or networks. Rather than stating, for each individual property, that its domain is the union of TRACK, LINE, and NETWORK, it is much more elegant to define those three classes as subclasses of PSET_COMP.

```mermaid
---
title: Property set "track properties relevant to rolling stock compatibility" (RDF/OWL)
---
classDiagram
    class PSet_Comp
    class float
    PSet_Comp --> float: track gauge
    PSet_Comp --> float: maximum axle load
    class Track
    class Line
    class Network
    Track --|> PSet_Comp: subClass of
    Line  --|> PSet_Comp: subClass of
    Network  --|> PSet_Comp: subClass of
    Line --> Track: aggregates
    Network --> Line: aggregates
```

Several property sets may apply to a track. As a track is a physical object, we can also state that TRACK is a subclass of PHYSICAL_OBJECT, which we can characterize with a mass and a volume (that does not sound very interesting, maybe I should choose a better example).

_Note: the aggregation relation between NETWORK, LINE, TRACK is only provided for demo purpose. RSM handles these quite differently._

# Looking back: Who is afraid of "multiple inheritance"?
"Multiple inheritance", a taboo to many programmers, becomes perfectly natural from an RDF perspective.

In OOP, Multiple Inheritance is the combination of different types. It is painful at times (see the [diamond problem](https://en.wikipedia.org/wiki/Multiple_inheritance)), is well supported in some languages and much less so in others, so platform-independent models usually shun it.

In RDF, multiple inheritance translates to "intersection of sets" because RDF classes are sets. And intersections are "perfectly natural and occur all the time", to quote Riccardo Santoro. The class of red physical objects is the subclass of (=intersection of) the class of physical objects and the class of red objects, simply. What is wrong with that?

# Property sets as superclasses: why not single properties?

A property set may encompass (= be the domain of) a single property. In such case, all the above boils down to the classical definition of an RDF property, and all of a sudden becomes obvious. All a property set does is, *naming* (providing an identifier for) the set of all things that have all properties listed in the property set, rather than only referring to some "blank node" (the intersection of all property domains).
