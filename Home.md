Welcome to the SemanticRSM wiki!

Please note that this Wiki is NOT an introduction to [RSM](https://rsm.uic.org) for beginners: it only supports the current developments. Some previous knowledge about network representation and RTM or RSM is expected.

**Quick start: [[Topology]]**

# Modelling rules and conventions
See [[Modelling guidelines and conventions]].

A transversal feature is "property set". Such property sets are sometimes used (see for instance IFC) and can be defined cleanly using basic RDFS. See [[Property sets]].

# Packages
"Packages" are understood,in the RDF context, as possible linked vocabularies. For the time being, all vocabulary items are in a single file.

## Available
* [[Ports]]: about elements having ports and connections between ports. A lightweight ontology for multiple usages, incl. semantic linking with IFC Ports and their more elaborate, reified connections.
* [[Topology]]
* [[Location]]

## Not yet there
* [[RinfBase]] - all the linkage to external vocabularies (currently, only geosparql)
* [[Network]] (incl. network levels)
* [[Linear referencing]] (the former RSM "Positioning" package covered both geographic referencing and linear referencing)

## Linked vocabularies
* quantities and units: to be decided. See [[Quantities and units]].

## To be developed
* extend geosparql classes for taking into account vertical coordinates etc.
* time dependency, validity dates
* time axis package (W3C recommendations are evolving... RSM 1.x is based on 2020 update). See [W3C page](https://www.w3.org/TR/owl-time/)

# Room for simplification?
## Rationale... and caveats
In the context of Infrastructure Managers, we may quote here INFRABEL: "any of our attempts to simplify RSM resulted in going back to the original".

In the narrower context of RINF, there may be room for simplification. The package documentation provides some hints, and also justifies the design choices leading to apparent complexity.

## Understanding "simplification"
Simplification has two quantitative aspects:
* limiting the size of terminology files (number of classes, properties, individuals)
* limiting the size of assertion files (number of assertions)

However, quantitative reductions should be balanced with the loss of expressiveness.

**More importantly, simplicity is a quality:**
* clear concepts and concept hierarchy
* proper use of existing vocabularies (geosparql, ...)
* proper "packaging"

all of which is not expressed in "numbers of".

# Examples
[coming...]

# Toolsets
Most used toolsets are open source or shareware.

See [[About the toolsets]] for details.

<categorytree mode="pages" class="categories">package</categorytree>


