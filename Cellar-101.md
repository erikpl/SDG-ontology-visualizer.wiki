# Cellar Summary 
This is a summary of the huge Cellar documentation. 
## Semantic Web Technologies
### URI
**URIs** are uniform source identifiers. A URI can be mapped to a web page, thus becoming **dereferenceable** and transforming into a URL, or it can just exist on its own as an identifier and be mapped to a web page later. URIs don't change, unlike URLs. 
When we retrieve a URI from Cellar it returns either RDF (for a computer) or the content related to the URI (for humans). This is **content negotiation**.

### Semantic modelling concepts
* **Triple** minimal unit of information composed of subject, predicate/property and object/value.
* **Triplestore** database of triples. 
* **Subject** any entity upon which we can define properties, always a URI.
* **Property** or predicate, verb explaining how the object is related to the subject, always a URI.
* **Object** can be URI or a literal value with its datatype.
* **Ontology** formal model that allows knowledge to be represented for a specific domain. Describes the types of things that exist (classes), their relationships (properties) and the local ways those classes and properties can be used together (axioms).
* **RDF** resource description framework, a family of international standards for data interchange on the web.
* **RDFS** RDF schema that provides description of vocabularies to structure RDF resources.
* **OWL** ontology web language, uses classes, entities and properties to define an ontology.
* **SKOS** simple knowledge organization system.
* **SPARQL** language used to querying RDF triplestores.
* **SPARQL endpoint** access service to a tripestore that receives the queries and responds. 

## Access to Cellar
EUR-Lex are front-ends for the Cellar repository. 
For a machine, Cellar should be accessed with a RESTful interface, or with a SPARQL endpoint if we only metadata is needed (without content). 

## RESTful API
### Main concepts 
#### FRBR
**Functional Requirements for Bibliographic Records (FRBR)** conceptual entity-relationship model developed by some irrelevant people that relates user tasks of retrieval and access in online library catalogues and bibliographic databases.

![image](https://user-images.githubusercontent.com/54811426/155847104-2609249b-60c5-4191-92b4-f104d125c42a.png)

3 groups of entities:

1. **WEMI** represent the products of intellectual or artistic endeavor, foundation of the FRBR.

   * **Work** distinct intellectual or artistic creation, ex. some Beethoven work (but not expressing it).   
   * **Expression** specific intellectual or artistic form that a work takes each time it's "realized", ex. an expression of a Beethoven work can be the musical score he wrote down.  
   * **Manifestation** the physical embodiment of a expression of a work. As an entity, manifestation represents all physical objects that have the same characteristics (both intellectual content and physical form, ex. a recording of the Beethoven expression.
   * **Item** a single exemplar of a manifestation, ex. each sold CD of the recording. 
2. **Person** and **Corporate** body, responsible for the custodianship of Group 1's intellectual or artistic endeavor. Responsible for the intellectual or artistic content. 
3. Subjects of Group 1 or Group 2's intellectual endeavor, like **Concepts**, **Objects**, **Events** and **Places**. You can have a work about another work, or a work about a person. 

The types of documents saved in Cellar are legislative data, general publications, tender documents and research documents. In Cellar, FRBR is used to represent a publication at different levels of abstraction. Cellar realizes the WEMI pattern through three (looks like 4?) different hierarchies:

1. **Hierarchy work-expression-manifestation-content stream** (WEMC) is composed by

   * A work, which covers W of WEMI, which may embed:
   * Several expressions, which covers the E in WEMI, and is defined as the realization of a work in specified language and may embed:
   * Several manifestations, which covers the M in WEMI, and is defined as the instantiation of a work in the language defined by the embedding expression, and in a specific format, and may embed:
   * Several content streams, a content stream is the I in WEMI, and is defined as the entity that actually has the information of the manifestation, usually a document written in the language and format specified by the embedding manifestation

2. **Hierarchy dossier-event**

   * **Dossier* (W in WEMI) (a dossier is a collection of documents about a particular person, event, or subject), may embed:
   * Several events (E in WEMI)

3. **Hierarchy event** or **top level event hierarchy** because it consists only of an event.
4. **Hierarchy agent** hierarchy solely composed by an agent (W in WEMI).

#### Notices 
There are 5 types of a **notice**: tree, branch, object, identifier and rdf-notice. The explanations below refer to the WEMC stream hierarchy. All metadata is decoded in the given decoding language. 

A **tree notice** is an XML document including:
* all the work's metadata
* all available expressions' metadata
* all available manifestations' metadata for each expression.

A **branch notice** is a content language specific XML document including:
* the work's metadata
* the metadata of the expression in the given content language
* all available manifestations' metadata for that expression

Branch notice is a subset of the tree notice.

An **object notice** is a content language specific XML document with the metadata for a specific resource (work/expression/manifestation). It's a subset of the tree notice because only one object is in scope, while hierarchically dependent objects aren't included (ex. we take an expression but not its manifestations). 

An **identifiers notice** is an XML document containing the synonyms of a list of resource URIs. 

An **RDF-object notice** is the RDF/XML notice format for a specific resource (work/expression/manifestation/dossier/event/topLevelEvent/agent). 

An **RDF-tree** notice is the RDF/XML format for the tree whose root is a specific resource (work/dossier/topLevelEvent/agent).

#### Resource URIs

Each resource in Cellar is globally identified by a URI composed as follows:
> http://publications.europa.eu/resource/{ps-name}/{ps-id}

{ps-name} is the name of the production system (one of these):  
`cellar, celex, oj, com, genpub, ep, jurisprodence, dd, mtf, consolidation, eurostat, eesc, cor, nim, pegase, agent, uriserv, join, swd, comnat, mdr, legissum, ecli, procedure, procedure-event, eli, imms, planjo`
I think we need to use `celex` because it's what EUR-Lex uses to identify its documents.

{ps-id} is the resource's unique identifier and has a structure that depends on the value of {ps-name}. `cellar` is the only production system's name reserved to the Cellar application and its identifiers follow the following conventions.

(the examples are just made up, based on the actual examples from the documentation)
If {ps-id} == cellar:  

| Type of resource        | {ps-id}                              | Example                           |
| ----------------------- | ------------------------------------ | --------------------------------- |
| work/dossier/event/agent| {work-id}                            | b387hf984-438h-0394j              |
| expression              | {work-id}.{expr-id}                  | b387hf984-438h-0394j.001          |
| manifestation           | {work-id}.{expr-id}.{man-id}         | b387hf984-438h-0394j.001.03       |
| content stream          | {work-id}.{expr-id}.{man-id}/{cs-id} | b387hf984-438h-0394j.001.03/DOC_1 |

Where:
* {work-id} is a valid UUID
* {expr-id} is a 4-chars numeric value
* {man-id} is a 2-chats numeric value
* {cs-id} is an alphanumeric value with the pattern DOC_x where x is an incremental numeric value

Else:

| Type of resource        | {ps-id}                              | Example                           |
| ----------------------- | ------------------------------------ | --------------------------------- |
| work/dossier/agent      | {work-id}                            | 83724DD7                          |
| expression              | {work-id}.{expr-id}                  | 83724D87.FRA                      |
| manifestation           | {work-id}.{expr-id}.{man-id}         | 83724D87.FRA.fmx4                 |
| content stream          | {work-id}.{expr-id}.{man-id}.{cs-id} | 83724DD7.FRA.fmx4.L_298FR.892.XML |
| event                   | {work-id}.{event-id}                 | 138132.123213                     |

Where:
* {work-id} is an alphanumeric value
* {expr-id} is a 3-chars ISO_639-3 language code
* {man-id} is an alphanumeric value identifying a file format (FORMEX, PDF, XML..)
* {cs-id} is an alphanumeric value identifying the name of the content stream
* {event-id} is a numeric value

For practical reasons, URIs are abbreviated onto a **CURIE** (compact URI) format. This is done by making the production system name the alias of the system base URI. For example if we declare the namespace  
`xmlns:celex=http://publications.europa.eu/resource/celex/`  
we can abbreviate long links into just `celex:whatever_comes_here`.

### Available services in the Cellar API
#### WEMI services 
Not sure what to write here yet because we need to decide on a method.

## TL;DR
I think we need to use SPARQL to find all the URIs that are relevant for SDG x and then use the API to get the policies (with the URIs) from the Celex production system (which is also available on EUR-Lex) and put them in our ontology for easy access. I think we need to get the tree notice for the work (a specific policy) in order to get the contents of each of its manifestations (actual policy documents), although I don't know why there would be multiple manifestations of the same policy. Or maybe a branch notice, to be able to specify the language. Or maybe just the object manifestation notice, to get only the policy documents without any work or expressions? Or maybe just the content stream of the manifestation? Or a content stream collection? 
