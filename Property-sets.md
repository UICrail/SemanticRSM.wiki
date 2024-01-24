# Purpose
Property sets are commonly used in IFC. A property set is a set of properties that are usually expressed together, and may apply to very different objects. Example: property set "spatial dimensions of box-like objects", that may comprize length, height, width.

Such property sets are best defined in UML by attaching attributes to some abstract ancestor class. Avoidance of multiple inheritance (a widespread syndrome) however spoils the brooth.

# Current implementations in RDF
## Ontorail
Following the above example:

The property set "spatial dimensions..." would be defined as an owl:class, superclass to any class of box-shaped things: shoebox class, maritime container class, rubikube class...

Properties length, height, width are defined with domain = the property set, range = a class for numeric values with units (to be defined).

In such way, any class that has "spatial dimensions..." as its superclass will be in the domain of length, height, and width properties. When those properties are needed for class X, just assert that X is a rdfs:subClass of "spatial dimensions...".

Note: in UML, multiple inheritance would most likely result from using this approach to the definition of property sets - enough to make it impopular (while correct and usable). In the context of RDF, and despite apparent similarities, there is no such thing as inheritance - only memberships of elements in sets (classes are, basically, sets). A blue box-shaped container is, at the same time, a member of the set of "blue objects", a member of the set of "box-shaped objects", etc. The class of blue box-shaped containers is the intersection of the class of blue things, the class of box-shaped things, etc.

Riccardo Santoro once said (in substance) "multiple inheritance is perfectly natural and happens all the time" and that is what he meant.

## IfcOwl
<to be completed>
