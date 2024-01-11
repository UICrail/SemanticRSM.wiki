# Foreword
The content of this page is copied from a presentation, lacking time, and may need to be adjusted.

# Definitions
![Ports, connexity, navigability](https://github.com/UICrail/SemanticRSM/blob/main/illustrations/Slide09_connexity_navigability.png)

# Connexity

# Navigability
## Expression
A navigability is expressed from exit port to exit port, in the intended travel direction. It materializes as an object property, the domain and range of it being Port.
![expressing navigability](https://github.com/UICrail/SemanticRSM/blob/main/illustrations/Slide10_expressing_navigability.png)
Such representation allows to declare the navigability property as transitive (which was not possible in RSM 1.x).

The following example uses a fictitious network; all integer numbers are port numbers:
![using navigability: test case, in Protégé](https://github.com/UICrail/SemanticRSM/blob/main/illustrations/Slide11_using_navigability.png)

As shown, internal navigabilities "inside" non-linear element are _**not**_ described by pairing ports of the non-linear elements: this would not work in general. The reader is invited to sketch out a counterexample ;)

## Expressing non-navigability?
RSM 1.2 expressed directional (non-)navigability by using a 4-valued attribute (None, AB, BA, Both). Here we use 0..2 property instances to express these four cases. In RSM 1.x, "None" explicitly documents that navigability is not given in any direction, something we do not have in the proposed vocabulary: the navigabilities might be undocumented, which does not mean negated (open world assumption). In UML, "AB" implies "not BA" (and conversely, "BA" implies "not AB"): closed world assumption.

Whether this is a significant issue is open for debate.

