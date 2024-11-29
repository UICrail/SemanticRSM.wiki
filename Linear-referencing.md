# Purpose

Linear referencing is understood in the sense of ISO 19148. Kilometric points are one flavour of linear referencing that is widely used by railways. Curvilinear abscissa is another one.

In RSM, geographic referencing (on the surface of the earth), linear referencing (along railway tracks or lines, and possibly along other artefacts such as tunnels, platforms, overhead contact lines, footpaths), and geometric referencing (on drawing or screen coordinates, in engineering coordinate systems) are treated on equal footing, from a modelling point of view.

This does not mean that _data_ based on any of these referencing systems have equal _value_ or relevance. Linear referencing is and shall remain important in a guided transport system where inaccuracies on the geographic coordinates may lead to picking the wrong track or the wring platform edge. Also, the remaining distance to the end of a movement authority or to a point to be protected is always expressed along some "Linear Element" in the sense of ISO 19148.

_Note: as opposed to RSM LinearElement which is limited **by convention** to a stretch from a junction to the next, a Linear Element in the sense of ISO 19148 may intersect any number of other linear elements. Otherwise both are quite similar._

# Definition
**Linear referencing** is, according to ISO 19148:2021, section 3.10:
> [the] specification of a location relative to a linear element as a measurement along (and optionally offset from) that element.

_Note: the term "location" will be replaced by "position", in line with previous RTM/RSM terminology as well as ISO 19133 and section 2 of ISO 19148, Annex B. In RTM/RSM, "location" however means "location _of some net entity_ (such as a signal, a speed restriction zone, etc.)"_

# Problem statement
## General problem

Linear referencing related problems are exposed in ISO 19148. We may mention two RSM capabilities that the ISO standard attempts to solve:
1. capability to convert data from one linear referencing system to another and back (round tripping) without errors (other than rounding errors);
2. capability to associate (spot) spatial positions (positions on earth surface) with linear positions (positions along a linear element, possibly with an offset) bidirectionally and, again, without errors other than those dependent on the precision of the referencing systems involved and on arithmetic processing.

Both capabilities are obviously required by many use cases.

## Particular problem

In RSM, class Linear Element is the natural candidate for supporting linear referencing. Linear elements can be associated with very different things, either material or immaterial (tunnels, catenaries, block sections, station platform edges...). This make "abstract" linear elements valuable.

RTM 1.0 (2016) transposed linear referencing concepts into the Positioning package. Its latest revision (RSM 1.2) referred to ISO 19148:2021. The development of the "semantic" version of RSM now provides an opportunity to revise the transposition, with even tighter adherence to the 2021 revision of ISO 19148, using the expressiveness of RDF/OWL (replacing UML) to seek further conceptual clarification and, where possible, simplification.

# Available ontologies

No ontology seems to implement ISO 19148 in full. [Linked Open Vocabularies](https://lov.linkeddata.es/dataset/lov) does not return any vocabulary when searching for "19148". However, some vocabularies include terms explicitly referring to ISO 19148. These are related to the DATEX model.

## About DATEX

[DATEX II](https://datex2.eu/) is a CEN/TS 16157 under CEN/TC 278 (road transport and traffic telematics).

DATEX II is, quoting from that website:
> [...] the reference data standard in Europe for road traffic and travel information. With Version 3, DATEX II is now at the heart of connectivity, supporting the digitalisation and exchange of road traffic and travel information.

DATEX II is published as an XML Schema, first approved by the EC in 2014. An XML schema is not being an ontology, and cannot be expected to deliver an ontology by simple automated transformation. However it could deliver useful ontology elements (structures, terminology, and definitions).

DATEX II is also published as a set of UML diagrams and JSON-LD files, but the situation and the status of these variants could be confusing, hence the explanations below.

The easiest overview on DATEX II is available as an [Enterprise Architect-generated site](https://docs.datex2.eu/v3.4/_static/data/v3.4/umlmodel/html/index.htm).

## Linked Datex II (datex) - deprecated

[Linked Datex II](https://lov.linkeddata.es/dataset/lov/vocabs/datex) (we quote) "gives URIs to all terms used within Datex II". It provides 389 classes and 1336 properties. The link to the vocabulary is however broken. A [GitHub repository from the author](https://github.com/OpenTransport/linked-datex2/blob/master/vocabulary.ttl) (Pieter Colpaert) is available, but was last updated 7 years ago. The Repository indicated that this repository is deprecated, and mentions the Linked Data mapping "adopted by the Datex standardization group itself".

## DATEX Official Linked Data mapping

The vocabularies are provided in JsonLD format under https://datex2.eu/vocab/3/...

These vocabularies are not listed on Linked Open Vocabularies.

## SRTI DATEX II

[SRTI Datex II](https://cef.uv.es/lodroadtran18/def/transporte/dtx_srti/#hasLinearElement) is (we quote) 
> An RDF/OWL vocabulary to represent SRTI DATEX II profile (according the Commission Delegated Regulation (EU) No 886/2013) within the European LOD-RoadTran18 action "Supporting the cross-border use of Road Traffic Data with Linked Open Data based on DATEX II (LOD-RoadTran18)" (Agreement No: INEA/CEF/ICT/A2018/1803421, Action No: 2018-EU-IA-0088). The vocabulary is used for mapping between DATEX II vers. 3 and LOD formats.

Last released in 2023 as version 1.1 under CC BY 4.0 (_although the ttl file bears version 1.0 dated 31/3/2022; the rdf/xml file bears the same date_).

## ISO 19148:2021 vs. Datex II v.3 vs. SRTI Datex

A direct comparison between Datex II v.3 vocabularies (abbreviated d2v3) and SRTI Datex (dtx_stri) is shown below:
* for the scope of our intended usage (Linear Referencing), dtx_srti is a superset of d2v3.
* dtx_srti however does not import d2v3 vocabularies, nor refer to d2v3 via prefixes.
* matches are shown in the table below; the matches are often approximative:

| ISO Class or property | d2v3            | dtx_srti peculiarities         |
| ----------------- | --------------- | ------------------|
| (packaging)       | d2v3 presents a flat list of classes with some subclasses | dtx_srti introduced some superclasses for packaging; for our case, "LinearReferencing" |
| Linear Element    | same definition, reference to ISO 19148, and subclasses | no labels; adds multiplicities |
| Position Expression | PointAlongLinearElement |   |
| Distance along linear element | same definition, reference to ISO 19148, and subclasses | no labels; adds multiplicities |
| Referent | ditto | ditto |
| Location reference | same class tree, but... | dtx_srti drops LocationGroup (of limited relevance in our case: not previoulsy used, but could be) |

## Missing modelling elements

Following classes are available in ISO 19148, necessary for our case, but not found in the Datex ontologies:
| Class or property | d2v3     | dtx_srti      |
| :---------------- | :------: | :-----------: |
| LinearReferencingMethod | not found | not found |

**Explanation**: d2v3 does not use the class diagrams proposed in ISO 19148 "as is", but performs some simplifications. Concerning Linear Referencing Method, it is mentioned in a note (package PointAlongLinearElement) but the three different variants of LRM (absolute, relative, interpolative) are implemented via three concrete classes, namely DistanceFromLinearElementStart (for absolute), DistanceFromLinearElementReferent (for relative), PercentageDistanceAlongLinearElement (for interpolative). These classes also settle other possible choices, e.g. using metre as distance unit, not using scaling, etc. These classes are derived from the abstract DistanceAlongLinearElement class.

Given the sometimes "baroque" linear referencing of legacy railway infrastructure, we cannot limit ourselves to those simplified classes.

## Alignment with current or previous versions of RSM

### Linear Element

LinearElement is modelled in RSM as a subclass of GeoSPARQL Feature. It is closest to LinearElementByString, defined in Datex as "A linear element defined by a line string (class GmlLineString)". However:
* GeoSPARQL does not impose using GML, WKT being the alternative;
* in GeoSPARQL, the linestring is a data property of a geosparql:geometry that is itself an object property of geosparql:Feature, a superclass of rsm_topo:LinearElement.

### Linear Referencing System

ISO 19148 defines Linear Referencing System:
1. as a package, i.e. a set of UML classes and types (and, consequently relations); see ISO 19148:2021 Fig. 14;
2. quoting from the definition in section 3.12, "set of linear referencing methods and the policies, records and procedures for implementing them".

dtx_srti has a superclass LinearReferencing acting as a package for classes such as PointAlongLinearElement that themselves can be considered subclasses of ISO 19148 PositionExpression, the "heart" of the Linear Referencing package (as it refers to a Linear Element, a distance expression, and a linear referencing method).

d2v3 does not define Linear Referencing [System], as it has no "superclasses as packages" like dtx_stri.

## Conclusion

dtx_stri is better structured (packages...), better annotated (labels and comments), and more complete (multiplicities...).

On the other hand, d2v3 is closer to being a de facto standard. Unfortunately, dtx_stri does not import it or reference it (expect for isDefinedBy _annotations_), and contains many identical elements, so its maintainability is compromised. This pleads for using s2v3.

**Imperfect alignment between d2v3 and rsm suggest define RSM classes as subclasses of selected classes in d2v3, with multiplicities adapted to the RSM context. When subclassing is not possible, SKOS properties to formally express similarities will be used. SKOS properties cannot be exploited directly for data aggregation, but will provide hints for developers or data managers.**

Moreover, some classes found in ISO 19148 but not in the available ontologies will have to be created.

# Uncertainties in values

DATEX II introduces a custom model for representing uncertainties in the positions of points. Roughly, uncertainties can be defined in two ways:
* using a set of confidence intervals (with 3 standard confidence levels) for each dimension, in the case of 3D coordinates;
* using an ellipse (in the horizontal plane; associated confidence interval to be checked) and a different convention for height.

This crucial aspect is dealt with in wiki page <add internal link>.







