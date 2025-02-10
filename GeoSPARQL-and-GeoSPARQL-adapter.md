# Reference
* GeoSPARQL 1.1 OGC standard publication: [OGC publication](https://docs.ogc.org/is/22-047r1/22-047r1.html)
* Ontology documentation: [OpenGeospatial GitHub pyLODE page](https://opengeospatial.github.io/ogc-geosparql/geosparql11/index.html)
* Various explanations and comments: [Spatial Data on the Web Best Practices](https://w3c.github.io/sdw/bp/)

# Link
[GeoSPARQL adapter: RDF Turtle file](https://cdm.ovh/rsm/adapters/geosparql_apater/geosparql_adapter.ttl)

# Usage
GeoSPARQL is used by:
* RSM Topology
* RSM Location

# Comments
## geo:Feature
Feature may be abstract (e.g. a radio coverage area) or concrete. Features are spatial things (geosparql:SpatialThing), and spatial things may move; quoted from the best practices document,
> A [Spatial Thing](https://w3c.github.io/sdw/bp/#dfn-spatial-thing) may move. We must take care not to oversimplify our concept of [Spatial Thing](https://w3c.github.io/sdw/bp/#dfn-spatial-thing) by assuming that it is equivalent to definitions such as Location (from [[DCTERMS](https://w3c.github.io/sdw/bp/#bib-dcterms)]) or Place (from [[SCHEMA-ORG](https://w3c.github.io/sdw/bp/#bib-schema-org)]), which are respectively described as “A spatial region or named place” and "Entities that have a somewhat fixed, physical extension".

In our context, geosparql:Feature is the superclass for topology objects, since the concepts match and all topology objects may be associated with some (0..*) geosparql:geometry.

## geo:hasDefaultGeometry
A sub-property of geosparql:hasGeometry which is:
> A spatial representation for a given Feature.
By definition, default geometry is:
> The default Geometry to be used in spatial calculations. It is usually the most detailed Geometry.

The nominal geometry to evaluate linear coordinates _may_ well be something else that "the most detailed" one. More fundamentally, the geometry may be observed (using a survey) or stated (in a CAD tool), which we do not know a priori. We therefore introduce nominalGeometry as another subproperty of hasGeometry that is not disjoint with hasDefaultGeometry.

# Adapter

![GeoSPARQL - RSM Topology adapter](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/Diagrams/GeoSPARQL%20topology%20adapter.png)

# See also

[Geographic information in OWL (and UML)](https://github.com/UICrail/SemanticRSM/wiki/Geographic-information-in-OWL-(and-UML))

