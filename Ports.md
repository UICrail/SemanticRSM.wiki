# Purpose

The "ports" vocabulary provides a tiny abstraction expressing: "Elements have ports; ports are linked".

Such abstraction is ubiquitous; for instance:
* RSM topology is about (railway) net elements being linked by navigability relations at their ends (in the case of a linear element such as a track section) or ... "ports" (in the case of complex railway areas);
* Rolling stock has an aspect best described with a similar "topology": vehicles are "elements", couplers are "ports", and the links convey traction and braking efforts, inter alia.
* IFC (Industry Foundation Classes) has a class IfcPort. IfcPorts are contained in an IfcElement; the containment is expressed via class IfcRelConnectsPortToElement. Relations between ports are reified too, and transit via instances of IfcRelConnectsPorts. See [IfcPort in IFC 4.3 Add 2](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcPort.htm)
* the ARCADIA metamodel describes components having ports, with links establishing a 1-to-1 relationship between ports; this pattern is applied to behavioral components in parallel to physical components, and to functions too, in a slightly different style. See [the ARCADIA Metamodel reference](https://mbse-capella.org/resources/arcadia-reference/Arcadia%20Language%20-%20MetaModel.pdf).

However, no (upper or general) ontology seems to deal with such basic pattern, maybe because they are too close to a basic knowledge graph: they replace simple vertices by complex ones, consisting in ports attached to the surface of each vertex.

An attempt to provide a thorough "ports" ontology was [published in 2004 by Paredis and Liang.](https://www.researchgate.net/publication/250022694_A_Port_Ontology_for_Conceptual_Design_of_Systems#fullTextFileContent).

The proposed ontology is based on the above. Whether it is really useful is a matter for discussion.