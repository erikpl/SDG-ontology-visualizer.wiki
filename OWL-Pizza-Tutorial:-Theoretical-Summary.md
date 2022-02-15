_This summary was made by copy-pasting my highlights of the OWL Pizza Tutorial. Since the text is largely a practical introduction to Protegé, those parts have been left out from this summary. So has other perceived redundancies._




Ontologies are used to capture knowledge about some domain of interest. An ontology describes the concepts in the domain and also the relationships that hold between those concepts. Different ontology languages provide different facilities.

It has a richer set of operators - e.g. intersection, union and negation. It is based on a different logical model which makes it possible for concepts to be defined as well as described. Complex concepts can therefore be built up in definitions out of simpler concepts. Furthermore, the logical model allows the use of a reasoner which can check whether or not all of the statements and definitions in the ontology are mutually consistent and can also recognise which concepts fit under which definitions. The reasoner can therefore help to maintain the hierarchy correctly. This is particularly useful when dealing with cases where classes can have more than one parent.

An OWL ontology consists of Individuals, Properties, and Classes 

Individuals, represent objects in the domain in which we are interested 

In OWL, it must be explicitly stated that individuals are the same as each other, or different to each other — otherwise they might be the same as each other, or they might be different to each other. 

Properties are binary relations on individuals - i.e. properties link two individuals together. 

Properties can have inverses. 

Properties can be limited to having a single value – i.e. to being functional. They can also be either transitive or symmetric. 

OWL classes are interpreted as sets that contain individuals. They are described using formal (math- ematical) descriptions that state precisely the requirements for membership of the class. 

Classes may be organised into a superclass-subclass hierarchy, which is also known as a taxonomy. Subclasses specialise (‘are subsumed by’) their superclasses. 

As mentioned previously, an ontology contains classes – indeed, the main building blocks of an OWL ontology are classes. 

The empty ontology contains one class called Thing. As mentioned previously, OWL classes are interpreted as sets of individuals (or sets of objects). The class Thing is the class that represents the set containing all individuals. Because of this all classes are subclasses of Thing. 

Having added the classes Pizza, PizzaTopping and PizzaBase to the ontology, we now need to say these classes are disjoint, so that an individual (or object) cannot be an instance of more than one of these 

OWL Classes are assumed to ‘overlap’. We therefore cannot assume that an individual is not a member of a particular class simply because it has not been asserted to be a member of that class. In order to ‘separate’ a group of classes we must make them disjoint from one another. This ensures that an individual which has been asserted to be a member of one of the classes in the group cannot be a member of any other classes in that group. 

In OWL subclass means necessary implication. In other words, if VegetableTopping is a subclass of PizzaTopping then ALL instances of Veg- etableTopping are instances of PizzaTopping, without exception — if something is a VegetableTopping then this implies that it is also a PizzaTopping 

OWL Properties represent relationships. There are two main types of properties, Object properties and Datatype properties. Object properties are relationships between two individuals. In this chapter we will focus on Object properties; datatype properties are described in Chapter 5. Object properties link an individual to an individual. OWL also has a third type of property – Annotation properties3. Annotation properties can be used to add information (metadata — data about data) to classes, individuals and object/datatype properties. 

Each object property may have a corresponding inverse property. If some property links individual a to individual b then its inverse property will link individual b to individual a. 

If a property is functional, for a given individual, there can be at most one individual that is related to the individual via the property. 

If we say that the individual Jean hasBirthMother Peggy and we also say that the individual Jean hasBirthMother Margaret4, then because hasBirthMother is a functional property, we can infer that Peggy and Margaret must be the same individual. It should be noted however, that if Peggy and Margaret were explicitly stated to be two different individuals then the above statements would lead to an inconsistency. 

If a property is inverse functional then it means that the inverse property is functional. For a given individual, there can be at most one individual related to that individual via the property. Figure 4.19 shows an example of an inverse functional property isBirthMotherOf. This is the inverse property of hasBirthMother — since hasBirthMother is functional, isBirthMotherOf is inverse functional. If we state that Peggy is the birth mother of Jean, and we also state that Margaret is the birth mother of Jean, then we can infer that Peggy and Margaret are the same individual. 

If a property is transitive, and the property relates individual a to individual b, and also individual b to individual c, then we can infer that individual a is related to individual c via property P. 

If a property P is symmetric, and the property relates individual a to individual b then individual b is also related to individual a via property P. 

If a property P is asymmetric, and the property relates individual a to individual b then individual b cannot be related to individual a via property P. 

If the individual Robert is related to the individual David via the isChildOf property, then it can be inferred that David is not related to Robert via the isChildOf property. 

A property P is said to be reflexive when the property must relate individual a to itself. In Figure 4.24 we can see an example of this: using the property knows, an individual George must have a relationship to itself using the property knows. In other words, George must know herself. However, in addition, it is possible for George to know other people; therefore the individual George can have a relationship with individual Simon along the property knows. 

If a property P is irreflexive, it can be described as a property that relates an individual a to individualb, where individual a and individualb are not the same. An example of this would be the property motherOf: an individual Alice can be related to individual Bob along the property motherOf, but Alice cannot be motherOf herself 

Properties may have a domain and a range specified. Properties link individuals from the domain to individuals from the range. For example, in our pizza ontology, the property hasTopping would probably link individuals belonging to the class Pizza to individuals belonging to the class of PizzaTopping. In this case the domain of the hasTopping property is Pizza and the range is PizzaTopping 

It is important to realise that in OWL domains and ranges should not be viewed as constraints to be checked. They are used as ‘axioms’ in reasoning. 

It is possible to specify multiple classes as the range for a property. 

This means that individuals that are used ‘on the left hand side’ of the hasTopping property will be inferred to be members of the class Pizza. Any individuals that are used ‘on the right hand side’ of the hasTopping property will be inferred to be members of the class PizzaTopping. For example, if we have individuals a and b and an assertion of the form a hasTopping b then it will be inferred that a is a member of the class Pizza and that b is a member of the class PizzaTopping. 

Datatype properties describe relationships between individuals and data values. Object properties describe relationships between two individuals. 

A restriction describes a class of individuals based on the relationships that mem- bers of the class participate in. In other words a restriction is a kind of class, in the same way that a named class is a kind of class. 

In OWL we can describe all of the above classes of individuals using restrictions. OWL restrictions in OWL fall into three main categories:
    
- Quantifier Restrictions
- Cardinality Restrictions
- hasValue Restrictions.
    
We will initially use quantifier restrictions, which can be further categorised into existential restrictions and universal restrictions. 

Existential restrictions describe classes of individuals that participate in at least one relationship along a specified property to individuals that are members of a specified class. For example, “the class of individuals that have at least one (some) hasTopping relationship to members of MozzarellaTopping”. 

Universal restrictions describe classes of individuals that for a given property only have relationships along this property to individuals that are members of a specified class. For example, “the class of individuals that only have hasTopping relationships to members of VegetableTopping”. 

The restriction hasTopping some Moz- zarellaTopping is an existential restriction (as indicated by the some keyword), which acts along the hasTopping property, and has a filler MozzarellaTopping. This restriction describes the class of indi- viduals that have at least one hasTopping relationship to an individual that is a member of the class MozzarellaTopping. 

A restriction describes an anonymous class (an unnamed class). The anonymous class contains all of the individuals that satisfy the restriction – i.e. all of the individuals that have the relationships required to be a member of the class. 

One of the main services offered by a reasoner is to test whether or not one class is a subclass of another class. By performing such tests on the classes in an ontology it is possible for a reasoner to compute the inferred ontology class hierarchy. Another standard service that is offered by reasoners is consistency checking. Based on the description (conditions) of a class the reasoner can check whether or not it is possible for the class to have any instances. A class is deemed to be inconsistent if it cannot possibly have any instances. 

The ontology can be ‘sent to the reasoner’ to automatically compute the classification hierarchy, and also to check the logical consistency of the ontology. 

In order to demonstrate the use of the reasoner in detecting inconsistencies in the ontology we will create a class that is a subclass of both CheeseTopping and also VegetableTopping. This strategy is often used as a check so that we can see that we have built our ontology correctly. Classes that are added in order to test the integrity of the ontology are sometimes known as Probe Classes. 

The actual reason that ProbeInconsistentTopping has been detected to be inconsistent is because its superclasses VegetableTopping and CheeseTopping are disjoint from each other — remember that earlier on we specified that the four categories of topping were disjoint from each other. There- fore, individuals that are members of the class CheeseTopping cannot be members of the class VegetableTopping and vice-versa. 

Necessary conditions can be read as, “If something is a member of this class then it is necessary to fulfil these conditions”. With necessary conditions alone, we cannot say that, “If something fulfils these conditions then it must be a member of this class”. 

A class that only has necessary conditions is known as a Primitive Class. 

However, given our current description of CheesyPizza this knowledge is not sufficient to determine that the individual is a member of the class CheesyPizza. To make this possible we need to change the conditions for CheesyPizza from necessary conditions to necessary AND sufficient conditions. This means that not only are the conditions necessary for membership of the class CheesyPizza, they are also sufficient to determine that any (random) individual that satisfies them must be a member of the class CheesyPizza. 

A class that has at least one set of necessary and sufficient conditions is known as a Defined Class. 

We have converted our description of CheesyPizza into a definition. If something is a CheesyPizza then it is necessary that it is a Pizza and it is also necessary that at least one topping that is a member of the class CheeseTopping. Moreover, if an individual is a member of the class Pizza and it has at least one topping that is a member of the class CheeseTopping then these conditions are sufficient to determine that the individual must be a member of the class CheesyPizza. 

To summarise: If class A is described using necessary conditions, then we can say that if an individual is a member of class A it must satisfy the conditions. We cannot say that any (random) individual that satisfies these conditions must be a member of class A. However, if class A is now defined using necessary and sufficient conditions, we can say that if an individual is a member of the class A it must satisfy the conditions and we can now say that if any (random) individual satisfies these conditions then it must be a member of class A. The conditions are not only necessary for membership of A but also sufficient to determine that something satisfying these conditions is a member of A. 

Indeed, when constructing very large ontologies (with upwards of several thousand classes in them) the use of a reasoner to compute subclass-superclass relationships between classes becomes almost vital. Without a reasoner it is very difficult to keep large ontologies in a maintainable and logically correct state. In cases where ontologies can have classes that have many superclasses (multiple inheritance) it is nearly always a good idea to construct the class hierarchy as a simple tree. Classes in the asserted hierarchy (manually constructed hierarchy) therefore have no more than one superclass. Computing and maintaining multiple inheritance is the job of the reasoner. This technique8 helps to keep the ontology in a maintainable and modular state. Not only does this promote the reuse of the ontology by other ontologies and applications, it also minimises human errors that are inherent in maintaining a multiple inheritance hierarchy. 

For example, we could use an existential restriction hasTopping some MozzarellaTopping to describe the individuals that have at least one relationship along the property hasTopping to an individual that is a member of the class MozzarellaTopping. This restriction does not imply that all of the hasTopping relationships must be to a member of the class MozzarellaTopping. To restrict the relationships for a given property to individuals that are members of a specific class we must use a universal restriction. 

They constrain the relationships along a given property to individuals that are members of a specific class. For example the universal restriction ∀ hasTopping MozzarellaTopping describes the individuals all of whose hasTopping relationships are to members of the class MozzarellaTopping — the individuals do not have a hasTopping relationships to individuals that aren’t members of the class MozzarellaTopping. 

The above universal restriction ∀ hasTopping MozzarellaTopping also describes the individuals that do not participate in any hasTopping relationships. An indi- vidual that does not participate in any hasTopping relationships what so ever, by definition does not have any hasTopping relationships to individuals that aren’t members of the class MozzarellaTopping and the restriction is therefore satisfied. 

This means that if something is a member of the class VegetarianPizza it is nec- essary for it to be a kind of Pizza and it is necessary for it to only (∀ universal quantifier) have toppings that are kinds of CheeseTopping or kinds of Vegetable- Topping. In other words, all hasTopping relationships that individuals which are members of the class VegetarianPizza participate in must be to individuals that are either members of the class CheeseTopping or VegetableTopping.  
The class VegetarianPizza also contains individuals that are Pizzas and do not participate in any hasTopping relationships. 

We have converted our description of VegetarianPizza into a definition. If some- thing is a VegetarianPizza, then it is necessary that it is a Pizza and it is also necessary that all toppings belong to the class CheeseTopping or VegetableTop- ping. Moreover, if something is a member of the class Pizza and all of it’s toppings are members of the class CheeseTopping or the class VegetableTopping then these conditions are sufficient to recognise that it must be a member of the class VegetarianPizza. 

Reasoning in OWL (Description Logics) is based on what is known as the open world assumption (OWA). It is frequently referred to as open world reasoning (OWR). The open world assumption means that we cannot assume something doesn’t exist until it is explicitly stated that it does not exist. In other words, because something hasn’t been stated to be true, it cannot be assumed to be false — it is assumed that ‘the knowledge just hasn’t been added to the knowledge base’. 

To specify explicitly that a MargheritaPizza has toppings that are kinds of MozzarellaTopping or kinds of MargheritaTopping and only kinds of MozzarellaTopping or MargheritaTopping, we must add what is known as a closure axiom9 on the hasTopping property. 

A closure axiom on a property consists of a universal restriction that acts along the property to say that it can only be filled by the specified fillers. The restriction has a filler that is the union of the fillers that occur in the existential restrictions for the property10. For example, the closure axiom on the hasTopping property for MargheritaPizza is a universal restriction that acts along the hasTopping property, with a filler that is the union of MozzarellaTopping and also TomatoTopping. i.e. ∀ hasTopping (MozzarellaTopping ⊔ TomatoTopping). 

This has happened because we specifically ‘closed’ the hasTopping property on our pizzas to say exactly what toppings they have and VegetarianPizza was defined to be a Pizza with only kinds of CheeseTopping and only kinds of VegetableTopping. 

Value Partitions are not part of OWL, or any other ontology language, they are a ‘design pattern’. [...] They are solutions to modelling problems that have occurred over and over again.  

As mentioned previously, Value Partitions can be created to refine our class descriptions 

Value Partitions restrict the range of possible values to an exhaustive list, 

1.  Create a class to represent the ValuePartition. For example to represent a ‘spiciness’ ValuePartition we might create the class SpicinessValuePartition.
2.  Create subclasses of the ValuePartition to represent the possible options for the ValuePartition. For example we might create the classes Mild, Medium and Hot as subclasses of the SpicynessVal- uePartition class.
3.  Make the subclasses of the ValuePartition class disjoint.
4.  Provide a covering axiom to make the list of value types exhaustive (see below).
5.  Create an object property for the ValuePartition. For example, for our spiciness ValuePartition, we might create the property hasSpiciness.
6.  Make the property functional.
7.  Set the range of the property as the ValuePartition class. For example for the hasSpiciness property the range would be set to SpicinessValuePartition.
    

Let’s create a ValuePartition that can be used to describe the spiciness of our pizza toppings. We will then be able to classify our pizzas into spicy pizzas and non-spicy pizzas. We want to be able to say that our pizza toppings have a spiciness of either ‘mild’, ‘medium’ or ‘hot’. Note that these choices are mutually exclusive – something cannot be both ‘mild’ and ‘hot’, or a combination of the choices. 

A covering axiom consists of two parts: The class that is being ‘covered’, and the classes that form the covering. For example, suppose we have three classes A, B and C. Classes B and C are subclasses of class A. Now suppose that we have a covering axiom that specifies class A is covered by class B and also class C. This means that a member of class A must be a member of B and/or C. If classes B and C are disjoint then a member of class A must be a member of either class B or class C. Remember that ordinarily, although B and C are subclasses if A an individual may be a member of A without being a member of either B or C. 

It can be seen that in the case without a covering axiom an individual may be a member of the class SpicinessValuePartition and still not be a member of Mild, Medium or Hot — SpicynessValuePartition is not covered by Mild, Medium and Hot. Contrast this with the case when a covering axiom is used. It can be seen that if an individual is a member of the class SpicinessValuePartition, it must be a member of one of the three subclasses Mild, Medium or Hot — SpicinessValuePartition is covered by Mild, Medium and Hot. 

cardinality restrictions - specifies the exact number of P relationships that an individual must participate in. In this section we focus on Qualified Cardinality Restrictions (QCR), which are more specific than cardinality restrictions in that they state the class of objects within the restriction. 

Our definition of a FourCheesePizza describes the set of individuals that are members of the class Named- Pizza and that have exactly four hasTopping relationships with individuals of the CheeseTopping class. With this description a FourCheesePizza can still also have other relationships to other kinds of toppings. In order for us to say that we just want it to have four cheese toppings and no other toppings we must add the keyword ’only’ (the universal quantifier). This means that the only kinds of topping allowed are cheese toppings. 

Datatype properties link an individual to an XML Schema Datatype value or an rdf literal. In other words, they describe relationships between an individual and data values. 

A datatype property can also be used in a restriction to relate individuals to members of a given datatype. Built in datatypes are specified in the XML schema vocabulary and include integers, floats, strings, booleans etc. 

In addition to using the predefined set of datatypes we can further specialise the use of a datatype by specifying restrictions on the possible values. For example, it is easy to specify a range of values for a number. 

Remember that there is a property characteristic that states that a property with that characteristic can only be held by an individual once. By describing an object property as functional we state that any given individual can be related to at most one other individual along that property. 

We will create a NonVegetarianPizza to complement our categorisation of pizzas into VegetarianPizzas. The NonVegetarianPizza should contain all of the Pizzas that are not VegetarianPizzas. To do this we will create a class that is the complement of VegetarianPizza. A complement class contains all of the individuals that are not contained in the class that it is the complement to. Therefore, if we create NonVegetarianPizza as a subclass of Pizza and make it the complement of VegetarianPizza it should contain all of the Pizzas that are not members of VegetarianPizza. 

However, we need to add Pizza to the necessary and sufficient conditions as at the moment our definition of NonVegetarianPizza says that an individual that is not a member of the class VegetarianPizza (everything else!) is a NonVege- tarianPizza. 

As expected (because of Open World Reasoning) UnclosedPizza has not been classified as a VegetarianPizza. The reasoner cannot determine UnclosedPizza is a VegetarianPizza because there is no closure axiom on the hasTopping and the pizza might have other toppings. We therefore might have expected Unclosed- Pizza to be classified as a NonVegetarianPizza since it has not been classified as a VegetarianPizza. However, Open World Reasoning does not dictate that because UnclosedPizza cannot be determined to be a VegetarianPizza it is not a VegetarianPizza — it might be a VegetarianPizza and also it might not be a VegetarianPizza! Hence, UnclosePizza cannot be classified as a NonVegetarian- Pizza. 

OWL allows us to define individuals and to assert properties about them. 

A hasValue restriction, denoted by the symbol ∋, describes the set of individuals that have at least one relationship along a specified property to a specific individual. For example, the hasValue restriction hasCountryOfOrigin ∋ Italy (where Italy is an individual) describes the set of individuals (the anonymous class of individuals) that have at least one relationship along the hasCountryOfOrigin property to the specific individual Italy. 

As well as describing classes through named superclasses and anonymous superclasses such as restrictions, OWL allows classes to be defined by precisely listing the individuals that are the members of the class. For example, we might define a class DaysOfTheWeek to contain the individuals (and only the individuals) Sunday, Monday, Tuesday, Wednesday, Thursday, Friday and Saturday. Classes such as this are known as enumerated classes. 

This means that an individual that is a member of the Country class must be one ofthelistedindividuals(i.eoneofAmericaEnglandFranceGermanyItaly.a More formally, the class country is equivalent to (contains the same individuals as) the anonymous class that is defined by the enumeration 

OWL allows classes, properties, individuals and the ontology itself (technically speaking the ontology header) to be annotated with various pieces of information/meta-data. These pieces of information may take the form of auditing or editorial information. For example, comments, creation date, author, or, references to resources such as web pages etc. 

OWL has five pre-defined annotation properties that can be used to annotate classes (including anony- mous classes such as restrictions), properties and individuals:
1.  owl:versionInfo — in general the range of this property is a string.
2.  rdfs:label — has a range of a string. This property may be used to add meaningful, human readable names to ontology elements such as classes, properties and individuals. rdfs:label can also be used to provide multi-lingual names for ontology elements.
3.  rdfs:comment — has a range of a string.
4.  rdfs:seeAlso — has a range of a URI which can be used to identify related resources.
5.  rdfs:isDefinedBy — has a range of a URI reference which can be used to reference an ontology that defines ontology elements such as classes, properties and individuals.