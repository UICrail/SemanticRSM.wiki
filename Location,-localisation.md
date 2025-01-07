# Purpose
The ERA Vocabulary 3.0 (superseded) links Infrastructure Objects with Net Elements using properties hasAbstraction and hasImplementation. Unfortunately, infrastructure objects cannot generally be matched with one or more entire net element (think of tunnels, signals, ...).

The solution provided by RSM is, conceptually, to define locations referring to the topology, and net entities (infrastructure objects such as tunnels, switches, signals, speed restriction zones...) referring to locations. Locations can be spot (signal case), linear (track case, speed limit case) or areas (operational point case).

The RSM 1.x model is transposed here in RDF/OWL by making use, inter alia, of the LinearElementPart class that was suppressed before release of RTM 1.0. Now it has made a comeback , due to popular demand.

The proposed semantics are:

"An Infrastructure object is located at one or more spot, linear, or area location associated with net elements or parts thereof".

"One or more" is because a signal may address two tracks X and Y, and hence is located on one side of track X and the other side of track Y. Same applies to island platforms placed between two tracks for instance.

The location introduces an indirection, yet another piece of anecdotal evidence supporting the Fundamental Theorem of Software Engineering (see [wikipedia](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)).

Localisation is the operation consisting in linking some location with topology, geographic positioning, or linear positioning. Localisation logically lends its name to the package.

# Diagram (3/6/2024 revision; as shown 23/4)
![Diagram: RSM Location](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/Diagrams/RSM%20Location.png)

