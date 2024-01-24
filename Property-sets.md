# Purpose
Property sets are commonly used in IFC. A property set is a set of properties that are usually expressed together, and may apply to very different objects. Example: property set "spatial dimensions of box-like objects", that may comprize length, height, width.

# Implementations
## Ontorail
Following the above example:

The property set "spatial dimensions..." is defined as an owl:class, superclass to anything that is box-shaped: shoebox class, maritime container class, rubikube class...

Properties length, height, width are defined with domain = the property set, range = a class for numeric values with units (to be defined).

In such way, any class that has "spatial dimensions..." as its superclass will be in the domain of length, height, and width properties.

## IfcOwl
<to be completed>
