# Representation of floating point values in RDF
We follow the recommendations provided in [this open access paper by Jan Martin Keil and Merle Gänßinger, published in 2022](https://link.springer.com/chapter/10.1007/978-3-031-06981-9_10), by **using xsd:decimal for representing floating-point values**, rather than xsd:float or xsd:double.

This orientation raises a consistency issue with geosparql that uses xsd:double as a range for such properties as hasMetricLength, from which we derived hasNominalMetricLength (see geosparql adapter).