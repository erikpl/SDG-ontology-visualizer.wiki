# The document page
![image](https://user-images.githubusercontent.com/52598687/160107986-33140a6a-0859-4d68-b248-7c8f4cc546bb.png)

The document page can currently be accessed by clicking a link on the ontology page, in one of the boxes containing info about a particular target (subgoal), as shown here:

![image](https://user-images.githubusercontent.com/52598687/160108939-2ee6c926-4b07-4466-8f95-271c8dde25f6.png)

## Redux additions
In order for this page to have access to the information it needs, two new state variables have been added to the OntologyState type: selectedSDG and selectedSubGoal. Necessary types were added to redux/ontologyTypes.ts and the functionality related to them were added to ontologyReducer.ts. The selectedSDG, like selectedNode, is set when the user clicks one of the SDG buttons on the front page, and is routed to the ontology page. selectedSubGoal is set when clicking the link that brings you to the document page. This information is currently only used to display information about the chosen target on the document page.

## Components
### DocumentList (molecule)
A list of document boxes with a heading over it saying "Dokumenter". Currently only contains a single, placeholder document box. This component should be responsible for querying the backend for relevant documents (a single array of Document objects), creating the appropriate number of document boxes, and passing the necessary props into them. 

### DocumentBox (atom)
Currently non-functional accordion component. This needs to include props of type Document, as returned from the backend. Is planned to look very close to this Figma prototype: 

![image](https://user-images.githubusercontent.com/52598687/160115098-00c5543e-52fb-4668-90b4-20c36a1358ba.png)

## What needs to be done
### New components
* Search bar for querying specific documents
* Filter toggles for narrowing down search results

### Wanted functionality
* Documents being fetched from the backend, preferably in the documentList component
* Document information being displayed in the document boxes
* Clicking the SDG icon in the header should route back to the ontology page
* Additional links to the document page, at least one routing from the detail view on the ontology page
* Document page should adapt to selectedSubGoal not being set, instead displaying info and related documents to the selectedSDG. This will be relevant when linking from somewhere else than a subgoal container.