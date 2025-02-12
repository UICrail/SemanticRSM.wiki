Note: for the latest update, see the Topology 1.0rc2 page.

# About this update

The present page reflects version 1.0rc1 of the SemanticRSM topology vocabulary. It was first prepared for the purpose of documenting the proposed update (September 2024) of the ERA Vocabulary topology part (topology version 0.8 at the time), as a contribution to the RINF Topical Working Group on micro level organized by the European Agency for Railways: see [the corresponding ERA Ontology 3.1.0 GitHub repository](https://github.com/Interoperable-data/ERA-Ontology-3.1.0/pull/109).

Version 0.8 was not fundamentally changed, but a few classes were added to allow handling changes in topology (by having connections and navigabilities as classes, opening the possibility to making them temporal objects). The former connexity and navigability properties are kept, leaving the choice to use them directly (as in versions 0.1-0.8) or to derive them from the new connection and navigability objects (using property chains, an OWL2 feature).

# What is topology

Topology is one aspect of the railway network, considering the function "supporting and guiding rolling stock". Similar to mathematical topology, it is about "what part of the network can be accessed by a piece of rolling stock, from any given starting point, irrespective of geometric details".

As a piece of rolling stock at rest is on a piece of track, topology considers track sections as its fundamental element. Where track sections should start and end, and how they are related, is the "artful" part. Artful does not mean arbitrary, and the rationale is exposed below.

# What topology can do for you

Topology _alone_ allows to:

* Search for possible train paths on a network (leaving technical compatibility aside);
* Search for shortest paths: see the Prolog sample code in the Prolog folder of the repository.

Topology provides the foundations for uniform and unambiguous localisation of assets: infrastructure assets, either material (tracks, tunnels, balises...) or immaterial (speed restriction zones, fouling points, radio coverage areas...), and moving assets (vehicles, train consists).

# Disambiguation

Topology, as understood in the context of RSM (and RINF), should not be confused with:

* topology as defined in IFC (resting on the notions of distribution elements, ports, and connections), however not used by the IFC Rail extensions in IFC 4.3; see [the IFC online documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcDistributionElement.htm); note that the concepts are close and, in particular, the "distribution elements and ports" paradigm helped clarify the original RTM/RSM topology;
* topology as defined in OGC GeoSPARQL requirements, 2012, which expresses interactions between geometry elements: see this [OGC publication](https://www.ogc.org/standard/geosparql/).
* topology as defined in ISO 19107 and reflected in the [associated, informative (?) ontologies](https://github.com/ISO-TC211/ontologies/tree/main/iso19107/2003). Please refer to [this wiki page](https://github.com/UICrail/SemanticRSM/wiki/Geographic-information-in-OWL-(and-UML)) for more details about ontologies published by TC211.

# Origins

RSM Topology is meant to remain as close as possible to the topology originally published in RailTopoModel 1.0 (UIC IRS30100, 2016), itself based on pioneering works by SNCF (ARIANE model). The introduction of semantic technologies can be seen as a smooth evolution from conceptual models encoded in UML. However, the adoption of RDF/OWL, replacing UML, invites to re-engineer the original models, rather than translating then one-to-one, thus taking advantage of the higher expressiveness of RDF/OWL as well as its support for reasoning.

# Evolution factors and notable contributions

RTM 1.0, 1.1 and RSM extensions and implementation were discussed with INFRABEL experts late 2023.

INFRABEL set up an elegant and sophisticated way to represent "internal navigabilities" inside non-linear elements (representing stations, yards, ...); this feature allows to represent the MESO or MACRO levels of the network without storing all MICRO level details, while preserving navigability information.

INFRABEL extensions foot on RTM 1.0rc3 (ca. 2015), the latter containing a feature that was later dropped: the possibility to compose net elements from _parts of_ linear elements. This feature was re-introduced in SemanticRSM. This feature is not relevant to the ERA ontology and might not be useful to some other users: consequently, it is cleanly isolated from others features, although part of the same vocabulary.

# Topology: foundations

## Micro level and linear elements

The topological representation of railway networks conveys the idea of how vehicles _can_ run on the railway network. The MICRO level looks at tracks and the way they are connected. This suggests to represent the network as a graph with edges connecting nodes. But what are edges and nodes? In graph theory, nodes and edges can be associated with about anything, they are a structure without meaning. For instance, nodes could be airports with edges being airline flights; nodes can have any spatial extension (despite being _represented_ by points on schematic figures), edges need not be linear (e.g. couplers between wagons can be considered "edges"), and neither nodes nor edges need not denote anything material.

# Nodes

The fundamental choice of the "ARIANE (SNCF) / RailTopoModel / RailSystemModel / RTM (INFRABEL) family of models" is to consider all "really existing" network elements as nodes. An isolated track section is a single node (as it is not connected to anything else). In a complex network, track sections are joined at switches or crossings, therefore switches and crossings define where track sections (nodes of the network) start and end, while the functionality of switches and crossings define how vehicles can move from one track section to the next.

![Micro level nodes](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/illustrations/241208%20Topology%20illustrations%20-%20Micro%20nodes.png)

Similar to the "airports and flights" graph, network nodes have a spatial extension (a continuous stretch of track) - while edges are not material: the ability to travel from an incoming track, on the toe side of a switch, to either the through or the diverted track on heel side is expressed by an "edge" representing the _capability_ of a switch - or maybe a turntable, a crossing, etc.

The constructive details of track-changing device do not matter here. For instance, a switch permitting a speed of 30 km/h on the diverted branch may be replaced by another one, allowing 60 km/h: material construction will be affected, geometry too, but this does not change the topology.

Therefore, the switch itself is not represented by any node at topology level; only its "switching capability" is represented by graph edges.

# More nodes

Track sections are connected to other track sections at one of their extremities, and this is where a significant evolution took place w.r.t. earlier RTM/RSM models (to be precise, from RTM 1.0 until and including RSM 1.2).

In RTM/RSM, track sections (= linear elements at micro level) have two extremities that are not identified a priori, and the track sections are not oriented a priori. Imagine building a H0 scale model network: you would take track sections out of the box, and their extremities cannot be distinguished before the network gets assembled. RTM/RSM works exactly the same way: extremities of a track section (identified by "0" and "1") are designated as such by "positioned relations" pointing at ordered pairs of extremities (e.g. "extremity 0 of element X and extremity 1 of element Y), and further characterized by navigability ("a vehicle can, or cannot, travel from the first extremity in the pair to the second one").

When moving to semantic technologies, it is tempting to express the concept of "extremity" separately from the concept of "track section", and express their relationship via semantic properties, i.e. something we can express in plain language ("a linear element has exactly two extremities"; "an extremity belongs to a linear element"). We express the same realities as before (in RTM/RSM UML diagrams), but in a more familiar way.

Concerning the labels: we chose to use "port" instead of "extremity". While track edges and, generally, linear elements have two extremities, we also keep in mind nonlinear elements with more "ports". Non-linear elements could be viewed as polygons, and polygons have vertices which nobody would call "extremities". On the other hand, the term "port" more familiar than "vertex" and will convey the proper meaning to most ears. IFC also uses the term "port" for a similar concept, hence the choice.

Track sections will be further designated "linear elements", as the topology model is abstract and does not care about linear elements being tracks (MICRO level) or lines or corridors (MACRO level), etc. as long as two "extremities" or "ports" can be identified.

# Edges

Following the conceptual clarification where linear elements have two extremities, the links between track sections are actually established between their extremities. This what the RTM/RSM PositionedRelation class responsibility.

In the context of SemanticRSM, we chose to represent this link by an owl:ObjectProperty labelled "connectedWith". It is a symmetric property, again matching original RTM/RSM semantics.

One would expect the original association class in RSM, PositionedRelation to be matched by a reified property in SemanticRSM, i.e. an OWL class bearing the same name. That reified property could then bear the same attributes as the original (navigability, orientation). This was not our choice, essentially because our goal was direct reasoning on navigabilities, hence path finding only based on topology classes, properties, and standard reasoners.


# Non-linear elements

## Ports on non-linear elements

Nonlinear elements in RSM used to have a single "port" (the position on the nonlinear element could only be 0).

In the present proposal:
* nonlinear elements do not exist at MICRO level. Legacy implementations should replace nonlinear elements by zero-length linear elements. This provision ensures that navigabilities, and inferences about navigabilities, will always remain correct. 
* nonlinear elements have an outer structure (a list of __at least three__ ports), but
* nonlinear elements _do not have any inner structure_ (no internal relations between the ports).

As was previously the case, moving the network representation from MICRO to MESO or MACRO entails a data loss: all the internal details not needed at MESO level are discarded, which is the very purpose of having MESO. But there is no information loss on navigabilities, as explained below.

## Navigabilities involving nonlinear elements

The "inner structure" of nonlinear elements is _revealed_ by navigability relations between the ports of the non-linear element and other, connected elements. These navigabilities are of primary interest. Navigabilities can be computed directly from the "MICRO" level representation (individual track level). Since the MICRO level is of mandatory use for many applications, it is assumed to be permanently available, at least to the infrastructure manager. Consequently, there is no need to formally represent an intermediate computation stage such as "nonlinear element inner structure", in the form of a n X n matrix (assuming the nonlinear element has n ports). Encoding information in matrices should be avoided anyway, in the context of RDF, as RDF is based on the expression of binary relations in the form of triples (subject-predicate-object) and does not support matrices "out of the box".

Use cases other than navigabilities may make such inner structure desirable, in which case it could be introduced as an extension of the present topology representation without disturbing the basic proposal below.

# Diagram (SemanticRSM 1.0rc1 version)

## Approximating RDF/OWL with UML diagrams

We approximate the ontology by using UML class diagrams. No usage was made of more rigorous and "standard", but less familiar, representations of RDF in UML, using UML profiles such as OntoUML or ODM profiles. This is because we do not seek automated transformation from UML to OWL, such transformations not being supported satifactorily by software vendors. Please note that generalization links between associations (in UML parlance), reflecting super- and subproperties (in OWL parlance) are valid UML and is supported, inter alia, by Visual Paradigm.

Class rsm:Feature is an adapter class, subclass of geo:Feature, and gives access to geometric representations if so desired. See [[GeoSPARQL-and-GeoSPARQL-adapter]].

Property connectedWith is irreflexive, i.e. a Port MUST NOT be connected to itself. The irreflexive characteristic of this property is documented in the diagram for reference, but not in the ontology as it may lead to difficulties with most reasoners that do not support OWL2 Full.

![Topology diagram, 1.0rc1](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/Diagrams/Topology-10rc1.png)

# Element parts
## Purpose
The composition mechanism in RSM 1.x allows to assemble net elements into higher-level net elements, such as station tracks (all linear elements) into a single (nonlinear) net element abstracting the station. In this diagram, type "float" stands for xsd:double.

Using element parts allows to compose net elements in a way that may better match railway practice:

![schematic representation of a station, at various detail levels](https://github.com/UICrail/SemanticRSM/blob/main/illustrations/230112%20RINF%20analysis-Levels.png)

## Implementation
This feature, restored from RTM 1.0 RC3, only applies to linear elements, where the parts are defined by bounds. The bounds are defined using intrinsic coordinates.

# Expressing connexity and navigability
As in RSM 1.2 and its evolution, connexity and navigability are distinct concepts. However, both are expressed in a new way.

**Connexity**
* in RSM 1.2, connexity was expressed by positioned relations between net elements;
* here, connexity is expressed by relation between "adjacent" net element ports.

**Navigability**
* in RSM 1.2, navigability was expressed by an attribute of the positioned relation. It was oriented (not symmetric), but not transitive at MESO or MACRO levels;
* here, navigability is again expressed by a relation between ports (an object property), and by convention: **from exit port on a net element to exit port on the connected net element**. Again, navigability is oriented (not symmetric), but is **transitive**: standard reasoners (Pellet, HermiT...) can now perform path finding; custom algorithms are more easily written.

See [[Connexity and Navigability]] for full explanations.

# Link with geometry
Most classes are subclasses of era:Feature, itself subclass of geo:Feature, and can therefore be associated with geo:Geometry instances. Geometries can be expressed in various reference systems.

Handling geometry data as observable properties, RSM 1.2-style, will require additional work, possibly using geo:GeometryCollection, or (preferably) SOSA/SSN-style extensions that would be applicable to any other property.

# Possible topology simplification
For reference, "possible" does not mean "useful", let alone "recommended": this is for the reader to assess.

## Element parts
Station areas can be defined in multiple ways, e.g. related to signalling (RBC area?) or operations (station master responsibility area?). In a strict topological sense, station areas or similar can be defined as compositions of entire net elements, which is a loss of expressiveness. Whether this loss would be acceptable or not is a matter for debate.

In any case, the **class LinearElementPart would remain**, as it is needed for defining linear locations (it could move to the location package). The composite pattern involving NetElement and TopologyElement would no longer involve LinearElementPart: this is hardly a "simplification"...

## Intrinsic coordinates

In RSM 1.2, intrinsic coordinates are objects essentially expressing an **order relation** along a linear element. There is no mandated link with any kind of metrics.

Assuming that intrinsic coordinates are "normalized distance along" (this is one possible interpretation) and considering that the coordinate values are immutable, we could give up the reification of intrinsic coordinates and replace them by a data property. This would result in a minor simplification of the topology terminology, but a significant shrinking of assertions.

# To do
* proposed types (for intrinsic coordinate values or possibly port numbering) are very much provisional and might be dispensed of: maybe SHACL constraints on numeric values would do the job, as they do not carry any essential meaning.
[[category:package]]