# Rationale

Rolling stock typology is derived from the concepts encountered in various TSIs. The definitions are explicitly quoted in the annotations.

Rolling stock components (wheelsets etc.) will be part of another ontology: under preparation, esp. in consideration of FP5 TRANS4M-R project requirements.

Rolling stock performance characteristics (traction, braking, resistance to forward movement...) will be added when the needs are further identified.

# Provided ontologies

## Rolling stock typology

Link: [https://cdm.ovh/rsm/rolling_stock/typology/](https://cdm.ovh/rsm/rolling_stock/typology/)

By "typology", we refer to "types" in their traditional British meaning: locomotives, wagons, etc. are types (not to be confused with types as in "register of vehicle types", that refer to manufacturing types or series).

The design of the typology rests on the fact that rolling stock types are identified according to several mutually independent **features**:
* motored or not (2 choices, leaving power source aside)
* nature of payload (2 types: passengers and freight, so 4 possible combinations)
* vehicles vs. vehicle formations (2 choices)
* etc.

which leaves room for 16 combinations, some having a name reflecting a concept, some not. Then, there are the odd ones (On Track Machines)... Any attempt to set up a "classical" tree-like structure (a taxonomy) rests on the choices for ordering the features, e.g. first branching differentiating the vehicles from formations, second differentiating the motorization, third branching according to the payload.

The proposed ontology (now v. 0.6) tries to reflect this way of thinking by separating rolling stock (vehicles and formations) from their features. The diagram below, while outdated (version 0.1), tells the general idea:

![Diagram: rolling stock typology, v. 0.1](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/Diagrams/Rolling_stock_typology_0.1.png)

The proposal addresses composition on the left and features on the right. In the middle, you see the resulting classes embodying domain concepts and terminology such as "locomotive", "trainset", etc.

The list of concrete types (the classes in the middle) was deliberately kept flat, for the sake of simplicity, and also to avoid semantic errors. For instance, it would be tempting to state that _a slave locomotive is a particular kind of locomotive_, as the wording suggests. In reality, a slave locomotive is a locomotive without driving desk, so the "Liskov substitution principle" may fail: one cannot use a slave locomotive in lieu of a (conventional) locomotive, but only in addition.

Notes:
1. the diagram is "straight from Protégé desktop", using the OntoGraf plugin.
2. the arrows representing generalizations are reversed, compared to UML conventions. The general class is on the blunt side of the arrow, and the special class on the sharp side.
3. the ontology file includes extensive definitions, quoting TSIs whenever possible.

Substantial remarks:
1. the identification of types is not quite complete; EMU/DMU distinction for instance would require the formal description of energy sources (TBD).
2. heavy use is made of conjunctions (wrongly perceived as "multiple inheritance"): a wagon for instance is a vehicle AND is a thing designed for carrying freight. In other cases though, a restriction of a property value identifies the class (e.g. a trainset is a formation and has a fixed consist). Characterizing a concept by subclassing or by restricting a property value (with or without subclassing) is a matter of taste that is not easy to rationalize.
3. code implementations may interpret the conjunctions as classes (vehicle, formation) implementing interfaces (features are in fact property sets, and may translate to interfaces in the sense of Delphi, Java, or C# programming).