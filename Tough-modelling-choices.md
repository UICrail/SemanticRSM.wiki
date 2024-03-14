Here, we collect some common modelling choices to which there is no definite answer, just hints, pre-guidelines, so to say.

# Properties vs. Classes
There are railway vehicles, all of class VEHICLE. Vehicles:
* may carry passengers, freight, other payloads, or no payload at all: 4 options that also could be combined, resulting in 8 configurations (check for yourself);
* may be powered or not: 2 options that are independent of the above.

All these properties are independent, so you already have 16 combinations of properties.

Traditionally, some combinations are associated with a name:
* no payload + powered = locomotive (EN, FR) or Lokomotive (DE)
* passengers + powered = railcar (EN), autorail (FR) and sometimes Schienenbus (DE) if it runs on two axles
* passengers + no power = coach, or passenger carriage (EN), voiture (FR), Personenwagen (DE)

When such combinations have a name, this reveals that people (professionals, users, trainspotters) will also think in these categories. Defining classes that reflect such known combinations helps reading and using the model. Still, some polishing of the vocabulary (the preferred label for each class) will be needed, as the example shows.

Given the number of possible combinations, creating and naming each resulting class may add many pages to the dictionary and confuse users. Please consider that we did not even mention vehicle combinations: "multiple units", what a strange term by the way. And we also did not mention the power supply variants. For instance, SNCF went creative by calling multiple units that are both electric and diesel "amphibious", which endangered salamanders with certainly appreciate as a tribute.

So yes, an option would be to define subclasses of VEHICLE when there are common terms to name them, because that's how people talk and, ultimately, think. This means that other combinations of properties will be represented by plain instances of VEHICLE, plus the properties of interest. From a modelling perspective, there is a lack of homogeneity - so what? there are no "rules". The model maintainability is not affected (you can still add as many properties you want at VEHICLE or at subclass level without risking an oversight). Machines will be able to exploit it (it is easy to assert that "X is a coach entails that X can carry passengers"). Whether such lack of homogeneity would affect, positively or negatively, execution time or memory footprint is a premature question - we are at computation-independent level here. And in this particular case, the answer will heavily depend on use cases, so why bother?