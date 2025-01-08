# Purpose
The ERA Vocabulary 3.0 (superseded) links Infrastructure Objects with Net Elements using properties hasAbstraction and hasImplementation. Unfortunately, infrastructure objects cannot generally be matched with one or more entire net element (think of tunnels, signals, ...).

The solution provided by RSM is, conceptually, to define locations referring to the topology, and net entities (infrastructure objects such as tunnels, switches, signals, speed restriction zones...) referring to locations. Locations can be spot (signal case), linear (track case, speed limit case) or areas (operational point case).

The RSM 1.x model is transposed here in RDF/OWL by making use, inter alia, of the LinearElementPart class that was suppressed before release of RTM 1.0. Now it has made a comeback , due to popular demand.

The proposed semantics are:

"An (infrastructure) object is located at one or more spot, linear, or area location associated with net elements or parts thereof".

"One or more" is because a signal may address two tracks X and Y, and hence is located on one side of track X and the other side of track Y. Same applies to island platforms placed between two tracks for instance.

The location introduces an indirection, yet another piece of anecdotal evidence supporting the Fundamental Theorem of Software Engineering (see [wikipedia](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)).

Localisation is the operation consisting in linking some location with topology, geographic positioning, or linear positioning. Localisation logically lends its name to the package.

# Diagram
Simplified ontology diagram:

![Simplified Localisation ontology diagram](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/illustrations/250108%20localisation.png)

This is a simplified representation of the Localisation package.

Locations are "places on earth" associated with spatial objects, also called "Features" in GeoSPARQL, hence the geo:Feature superclass.

Locations can be expressed by coordinates or other means, such as a position along a track.

Locations should not be confused with the coordinates used to express them: these can vary (think of a moving object), can use various reference systems, be subject to measuring errors, etc.

We distinguish spot, linear, and area locations, excluding "volumes" (a subject better covered by BIM), in relation with the number of dimensions needed to describe them. Since dimensionality is different, spot, linear, and area location classes are disjoint. Class BaseLocation is defined as the disjoint union of spot-, linear-, and area location classes, so BaseLocation would be equivalent to an abstract superclass in UML (a class with no direct instances).

Please note that the same domain object can have several locations, according to the level of detail: e.g. a station would have an area location on a track plan, but a mere spot location on a passenger information map.

The Localisation vocabulary allows to express the location of spatial objects with respect to the network topology, _if relevant_.
If the network topology is irrelevant (example: the location of a downtown ticket vendor), there is not need to refer to it, as GeoSPARQL will express the geographic positioning using some standard serialization (WKT, GML...). You may even envisage a postal address, using other ontologies such as foaf.

In the simplest case, a location is expressed as a collection of topology elements (individuals of class NetElement). This could be expressed with an ordinary object property, with domain = BaseLocation and range = NetElement. We however chose to express this collection as a closed, ordered list, because:
* the order of the included net elements may be relevant, especially in the case of linear locations (mapped to a sequence of linear elements);
* being able to close the list (with a conventional "null" element) provides certainty about the data being complete.

Concerning the representation of such lists in OWL, see [About RDF OWL](https://github.com/UICrail/SemanticRSM/wiki/About-RDF-OWL). In the present case, we chose to use the List ontology published by Pauwels and Terkaj as a component of IfcOwl. This is because we do not need to represent the list as a container (with a particular identity and properties...); it suffices to represent the sequence of net elements as a linked list: a chain of items (individuals of class ListedElement), with each item pointing to a net element as contents, and to the next item in the sequence.

BaseLocation points at the first element in the list (using object property listedElement). A BaseLocation should however point to one list at most: having multiple lists (multiple first elements) would leave open the question "do we have all lists?", defeating the very purpose of having a closed list (see previous paragraph). Consequently, property listedElement should be declared a functional property, in the sense of OWL2.

In the case of an area location, the order of net elements in the linked list is arbitrary: the user may adopt whatever convention he/she would find useful, or leave it to the data processing (it is however good practice to adopt a convention, so that comparisons can be performed efficiently). In the case of area locations, the added value of having a list is limited to it being closed by a last, "null" element.

In the case of a linear location, all net elements involved are necessarily linear. The order in the list reflects the sequence of linear elements that would be traversed by a travelling vehicle (leaving navigability issues aside) from the first element to the last. This implies that all linear elements be connected, and also that each linear element be oriented. For that purpose, the class ListedLinearElement is used instead of ListedElement, and the data properties startsAt and endsAt set the orientation. Property values are intrinsic coordinates along the linear elements: value 0.0 at the first port, 1.0 at the second port.

By using values other than 0.0 and 1.0 (denoting extremities of linear elements), it is also possible to include parts of linear elements to one or another end of the sequence.

More generally, parts of linear elements can be referenced by any location (e.g. area location), replacing a ListedElement by a ListedLinearElement, thus giving access to the startsAt and endsAt properties. In practice, the lists will most likely be represented using blank nodes, so the presence of startsAt and endsAt property instances will actually determine the item type.

Finally, spot locations typically refer to one linear element: it suffices to provide a value to the startsAt property. Other properties of ListedLinearElement (not shown here) allow to stipulate a side (to the left or right of the linear element, taken in its nominal orientation from the first to the second port), a lateral offset, and even an application direction (think of signals that do not work in both directions).

As was the case in RTM/RS/1.2, a spot location can refer to more than one net element (think of a signal addressing converging tracks).




