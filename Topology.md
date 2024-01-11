# Disambiguation
In the context of RSM and RINF, "topology" should not be confused with:
* topology as defined in IFC (itself resting on ports)
* topology as defined in OGC GeoSPARQL requirements, 2012: see [OGC publication](https://www.ogc.org/standard/geosparql/)

# General
The topology package re-formulates the concepts already expressed in RTM 1.0, 1.1, and RSM 1.2 and its evolutions.

RSM extensions by INFRABEL were discussed. These extensions foot on RTM 1.0 RC3, which contained a feature that was later dropped: the possibility to compose net elements from _parts of_ linear elements. This feature is now re-introduced.

In addition, INFRABEL set up an elegant and sophisticated way to represent "internal navigabilities" inside non-linear elements (representing stations, yards, ...); this feature allows to represent the MESO or MACRO levels of the network without storing all MICRO level details.

In the present proposal, a more intuitive mechanism is set up for that purpose, resting on the introduction of "ports". As expected, linear elements have two ports (their extremities). Nonlinear elements in RSM used to have a single "port" (the position on the nonlinear element could only be 0). Now, nonlinear elements have an outer structure (a numbered list of ports) and an inner structure (the relations between the ports).

# Expressing connexity and navigability

See [[Connexity and Navigability]] for full explanations.

# Topology simplification

* considering intrinsic coordinates as "normalized distance along" (this is one possible interpretation) and considering that the coordinate values are immutable, we could give up the reification of intrinsic coordinates and replace them by a data property. This would result in a minor simplification of the topology terminology, but a significant shrinking of assertions.


[[category:package]]