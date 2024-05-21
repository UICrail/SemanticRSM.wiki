# Reference
* ontology file: [OpenGeospatial GitHub](https://opengeospatial.github.io/ogc-geosparql/geosparql11/index.html)
* explanations: [Spatial Data on the Web Best Practices](https://w3c.github.io/sdw/bp/)

# Usage
GeoSPARQL is used by:
* Topology

# Comments
## geosparql:Feature
Feature may be abstract (e.g. a radio coverage area) or concrete. Features are spatial things (geosparql:SpatialThing), and spatial things may move; quoted from the best practices document,
    > A [Spatial Thing](https://w3c.github.io/sdw/bp/#dfn-spatial-thing) may move. We must take care not to oversimplify our concept of [Spatial Thing](https://w3c.github.io/sdw/bp/#dfn-spatial-thing) by assuming that it is equivalent to definitions such as Location (from [[DCTERMS](https://w3c.github.io/sdw/bp/#bib-dcterms)]) or Place (from [[SCHEMA-ORG](https://w3c.github.io/sdw/bp/#bib-schema-org)]), which are respectively described as “A spatial region or named place” and "Entities that have a somewhat fixed, physical extension".