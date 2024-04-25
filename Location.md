# Purpose
The ERA Vocabulary 3.0 links Infrastructure Objects with Net Elements using properties hasAbstraction and hasImplementation. Unfortunately, infrastructure objects cannot generally be matched with one or more entire net element (think of tunnels, signals, ...).

The solution provided by RSM is, conceptually, to define locations referring to the topology, and net entities referring to locations. Locations can be spot (signal case), linear (track case, speed limit case) or areas (operational point case).

The RSM 1.x model is transposed here in RDF/OWL by making use, inter alia, of the LinearElementPart class.

The proposed semantics are:

"An Infrastructure object is located at a spot/linear/area location associated with net elements or parts thereof".

The location introduces an indirection, yet another piece of anecdotal evidence supporting the Fundamental Theorem of Software Engineering (see [wikipedia](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)).

# Diagram (25/4/2024 revision; as shown 23/4)
![Location package overview](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/Diagrams/Location.png)

Note: there is something looking like a magnificent "diamond-style multiple inheritance" case, which would cause UML modellers to shudder, but is perfectly natural in the RDF/OWL world. Except that inheritance does not exist in RDF/RDFS/OWL. There are subclasses, that's all.

# Room for simplification?
Maybe removing the "abstract" class "BaseLocation". It will be used for expressing the general relationship between infrastructure objects (a.k.a. RSM Net Entities) and locations though, so we cannot recommend pruning it away.

# To do
* offsets