# Problem statement
About the **need** to explicitly deal with units in data exchange, see "Unclear units stymie science", by Hanisch et al., in Nature, vol. 605, 12 May 2022 (free downloads are available).

Quantities and units used to be part of RSM Base package:
* quantity classes (length, mass...)
* a single unit class

SimpleRSM, the unofficial Python version of RSM, defined _instances_ for common units.

Surprizingly, there is no "universal standard" vocabulary for quantities and units. There are a few initiatives <to be added>.

The background question is when to use datatype properties vs. object properties. In the case of datatype properties, UCUM seems the only candidate for encoding the value and the unit in a single string.

Hints:
* on the geosparql github, QUDT seems to gather some support
* GeoSPARQL 1.1 however references UO (a.k.a. UOM)
* ERA (European Railway Agency) leans towards the adoption of QUDT
* When using Data[type] properties in the sense of OWL, we consider encoding the value as a string including the numeric part and the reference to the unit, using UCUM. Such representation is less prone to misuse, since it requires the consumer to parse the string in order to extract the numeric value and the unit.
* check IFC, esp. property set representation

