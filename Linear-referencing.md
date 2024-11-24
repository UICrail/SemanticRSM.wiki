# Purpose

Linear referencing is understood in the sense of ISO 19148. Kilometric points are one flavour of linear referencing that is widely used by railways. Curvilinear abscissa is another one.

# Definition
**Linear referencing** is, according to ISO 19148:2021, section 3.10:
<quote>[the] specification of a location relative to a linear element as a measurement along (and optionally offset from) that element.
</quote>

# Problem statement
## General problem

Linear referencing related problems are exposed in ISO 19148. We may mention two RSM capabilities that the ISO standard attempts to solve:
1. capability to convert data from one linear referencing system to another and back (round tripping) without errors (other than rounding errors);
2. capability to associate spatial positions (positions on earth surface) with linear positions (positions along a linear element, possibly with an offset) bidirectionally.

Both capabilities are obviously required by many use cases.

## Particular problem
In RSM, class Linear Element is the natural candidate for supporting linear referencing


# Available ontologies

