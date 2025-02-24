# Rationale for this version
This version results from the drafting of the localisation package, and amends 1.0rc1 accordingly. Main changes:
* The composite pattern, allowing to build topology elements by aggregating other topology elements or part of linear elements, is suppressed. It is replaced by references to locations on other elements or parts of elements, using the notions of linear or area location in the localisation package.
* The "hasPort" property, renamed "port", now has two subproperties "port 0", "port 1" to allow a distinction of ports that is not dependent on lexical conventions: such conventions can of course be kept, but they are not accessible to reasoners.
  * port0 and port1 are used on linear element and allow to orient them; orientation is needed for localisation ("where on the linear element...").
  * port0 can also be used on any non-linear element as a reference from which users can number the other ports, using any convention (e.g. clockwise, etc.).

In addition, there is one enhancement:
* Listed port, a subclass of Port and OWLList, allows to list ports in any suitable way (on nonlinear elements), if needed.

... and one simplification:
* The reified versions of connexities and navigabilities were removed. Reason is, while connexities and navigabilities can be seen as temporal objects (they may change with time, as network topology changes), their time bounds can be expressed using e.g. annotation properties, allowing filtering of connexities and navigabilities, detection of conflicts such as a navigability and a non-navigability applying at the same time to the same ports, etc.
  * The simplification is huge (no need to use property chains in order to link reified navigabilities with ordinary navigability properties);
  * The loss of expressiveness is negligible, as temporal reasoning is not expected to go beyond filtering.
  * Interoperability with the ERA ontology is maintained. As a matter of fact, ERA uses reified navigabilities, and a property chain in the ERA ontology adapter, similar to those removed from the present version of topology, will establish the link. Please keep in mind that the expressiveness of the present topology ontology is higher: ERA navigability data can be imported, but navigabilities in the present topology are transitive at MICRO level and all other levels as well, without the need to go back to MICRO. To our knowledge, no other topology implementation allows that.

# Topology: main diagram

The diagram uses the Graphol language as implemented in the EDDY ontology editor (see under tooling).

<img width="1363" alt="image" src="https://github.com/user-attachments/assets/91e0d3f1-fd61-47c3-93d0-50c0f6142661" />

