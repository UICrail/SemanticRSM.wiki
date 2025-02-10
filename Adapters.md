# Purpose of adapters

Using "external" ontologies requires adapters, most of the time. Adapters are small vocabularies, usually consisting of a few classes and properties that allow to relate the classes and properties in the CDM with the external elements, with following added value:
* **narrowing the meaning** of the external elements when used in the context of the Works, by means of subclass or subproperty relationships;
* **organizing the dependencies:** for instance, if SOSA/SSN is used by several CDM vocabularies, there should be a single adapter shared by all vocabularies, so **external changes would require the revision of that single adapter**.

# Current list of adapters

| External vocabulary | Concerned CDM vocabularies | Link |
| ------------------- | -------------------------- | ---- |
| SOSA/SSN            | RSM Topology               | [[SOSA SSN (observation, sampling, actuation)]] |
| GeoSPARQL           | RSM Topology, RSM Location | [[GeoSPARQL and GeoSPARQL adapter]] |
| ISO 19148           | RSM Localisation           | most likely, IFC classes based on ISO 19148 shall be used |
| IfcOwl              | RSM geometry           | [[IFC adapter]] |

