# Foreword
The content of this page is copied from a presentation, lacking time, and may need to be adjusted.

For a thorough presentation of the RSM Topology in its RDF/OWL form, see the Topology page

# Definitions

**relationToPort** is the top OWL object property that related a port to another (distinct) port.

This property is by itself meaningless, other than its two subproperties:
* **connectedToPort**: expresses geometric coincidence of two ports, but for possible geometric tolerances. Symmetric, transitive. Used to express that rails are connected, or that lines are connected to yards.
* **navigableToPort**: expresses that a vehicle may run (possibly under technical or operational conditions) form one port to another port without reversal (but possibly with external intervention, such as the rotation of a turntable). Not symmetric, transitive.

The transitivity of navigableToPort is a major change, compared to RSM 1.2, where transitivity was only available to the MICRO level. Transitivity makes path search immediately accessible to reasoners at all representation levels: MICRO (track level) knowledge is not required. How this was achieved is detailed below.

![Ports, connexity, navigability](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/illustrations/Topology%2C%20basics.png)

Please note that navigabilities are expressed in the direction of an assumed train movement, from exit port of a linear element to exit port on another linear element (the next one, or further ones by virtue of transitivity).

# Connexity

# Navigability
## Expression
A navigability is expressed from exit port to exit port, in the intended travel direction. It materializes as an object property, the domain and range of it being Port.
![expressing navigability](https://github.com/UICrail/SemanticRSM/blob/main/illustrations/Slide10_expressing_navigability.png)

Such representation allows to declare the navigability property as transitive (which was not possible in RSM 1.x).

The following example uses a fictitious network; all integer numbers are port numbers:

![using navigability: test case, in Protégé](https://github.com/UICrail/SemanticRSM/blob/main/Documentation/illustrations/Slide11_using_navigability.png)

As shown, internal navigabilities "inside" non-linear element are _**not**_ described by pairing ports of the non-linear elements: this would not work in general. The reader is invited to sketch out a counterexample ;)

## Expressing non-navigability?

RSM 1.2 expressed directional (non-)navigability by using a 4-valued attribute (None, AB, BA, Both). In UML, "AB" implies "not BA" (and conversely, "BA" implies "not AB"), and "None" implies neither AB nor BA: this is a result of the role multiplicity (exactly 1).

Here we use 0..2 property instances to express these four cases. The navigabilities might be undocumented, which does not mean negated (RDF open world assumption: what is not stated is possible).

Whether this is a significant issue is open for debate (see issue #11). Topology version 0.4 did not express non-navigabilities. In subsequent versions of Topology, non-navigability is included. In any case, using an explicit non-navigability property or not is a matter of convention rather than modeling.

