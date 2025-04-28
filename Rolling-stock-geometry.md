# Purpose
Providing some capability of representing rolling stock from a geometric aspect. "Some" sounds vague on purpose, as use cases are still being explored. Nevertheless, two fundamental representation capabilities are sought after, namely 1D (linear) and 3D.

## Capability: Linear geometry representation
A common question is, knowing the linear position of a front vehicle in a formation, where is its tail? does it clear some train detection zone?

Purpose is to link the train formation geometry with the geometry of the network it rides on. As many operationally relevant network data are characterized with linear coordinates (in the sense of ISO19148), train formation geometry ought to be mappable to linear referencing systems.

An interesting peculiarity is that train formations are not fixed-sized, solid objects: couplers and buffers have a significant elasticity and, especially in the case of long freight trains, the train length, from front buffer to end buffer, may vary by several meters according to traction of braking forces applied.

Representing linear geometry is essential for FP3.

## Capability: 3D geometry representation
A common question is, given a wagon on a track with some load on it, does it encroach the clearance gauge (thresholds, limits)? or did the container move in the course of the train travel (suspicious behaviour while still inside limits)?

Purpose is not to mimick all CAD functionality, for which suitable data exchange formats already exist. Specifically, we seek to be able to represent rolling stock (formations as well as vehicles) on a really existing track (not necessarily flat and straight, where track cant can significantly influence rolling stock geometry). The level of detail and accuracy of such representation depends on use cases, and is not postulated a priori.

Representing 3D geometry is important for FP5.

# Means
IFC (Industry Foundation Classes) is, since the Shit2Rail LinX4Rail project (2020-2023), a part of the Conceptual Data Model, a federation of models intended for use in the railway domain. IFC was initially intended for building information modelling (civil works and construction), which is relevant to the majority of railway assets.

The current version of IFC, as of April 2025, is IFC4X3_ADD2, not only includes 3D geometry capabilities but also track alignment representation (layout, profile, cant). IFC thus appears to be suitable for supporting both capabilities.

# Precautions
The use cases requiring linear geometry and those (also) requiring 3D geometry are very different, and the complexities of 3D geometry representation should not unduly contaminate the linear geometry representation.

# Proposals
## Linear Geometry
(reserved)

## 3D Geometry
3D geometry of vehicles and formations can be represented using IFC. Level of detail is not limited by IFC, but should be agreed upon. Use cases should be grouped by classes sharing a common, conventional level of detail, in order to limit the modeling and the application development efforts.