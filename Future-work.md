# Future work
The current solution still has some limitations, minor bugs and room for potential improvements, which will be discussed in this section. These could lay the foundation for further development, if needed.

## Bugs

 - SDG targets do not show up in the graph simulation, because they're filtered away somewhere in `getRelations.ts` after they are returned from the database.
 - Language tags in `LanguagePicker.tsx` are invisible on drag. The reason is unknown, as the code is written correctly. There may be an incompatibility of some sort, or some other non-syntactic reason for this.
 - The goal computation functionality does not work as it lacks data in the database.

## Limitations

 - The `SearchBar.tsx` component in `Frontpage.tsx` performs search directly on the database, which only contains Norwegian names for the entities. Thus, multilingual search is not possible on the frontpage, until the database triples are updated with English names, so that these may be used as keys in the `translations.ts` localization file. 
 - When altering the language prioritization in `LanguagePicker.tsx`, the documents are fetched anew, thus yielding different documents each time, which breaks the illusion of having an ordered list of documents sorted by language. A more complex document-fetching strategy would have to be implemented in order to fix this. 
 - The search for documents in `DocumentList.tsx` is seemingly multilingual, however, it is only pseudo-multilingual. That is, if there exists a document, in the document list, in language1, language2 and language3, then the user will only be able to search for this document in any of the three languages. However, if the document only exists in language1, then only language1 will yield any results. This is because the search tokens are not translated in real time, but simply look through all the titles of all the fetched documents from the database. In future work, an actual translation may be implemented, though it may be hard to translate SDG-lingo. Alternatively, some NLP process would be performed on each document to extract keywords, which would be saved in the database, allowing the search to happen in the backend, thus allowing the user to search all documents and not only the ones that have already been fetched. 

## Potential improvements

 - Filters for the documents in `DocumentList.tsx`, such as separating legislative acts from preparatory documents, and active documents from inactive ones (though the current database data only consists of active documents). 
 - The edges in the graph in `Graph.tsx` should be colored, or be distinguished in some way, based on the strength of the correlation between the entities. As it is now, it is hard to immediately see what kind of relationships the graph represents, though, colors and such may make it even more confusing. Either way, something should be done here. 
 - The translations are saved locally for now, but as the number of languages grows, the larger translations (such as the descriptions of SDGs and the target texts) should be fetched from the database, to prevent the localization files from growing too large. 
 - Perhaps make it clearer how the document list is composed, such as adding headings like "Documents available in English/German/LanguageX.." which would group the documents together in a more direct manner than implicit grouping. 
 - As it is now, a localization package is used to implement multilingualism. Each language has its own dictionary, which is indexed on demand, when switching languages. The dictionary contains UI terms like "About" and "Close", but also larger blocks of text such as the descriptions for an SDG. These larger blocks of text could instead be saved in the database, and fetched on demand. However, the UI terms, we would argue, should remain as they are. 
 - More data could be included for each SDG, such as an overview of the progress that is being done to reach the said goal. However, there should not be too much data, as to not overwhelm the user, especially seeing as this kind of data can be more easily accessed on other websites dedicated to that purpose. 
 - Some parts of the code would benefit from being separated into distinct functions in order to make the code more readable, maintainable and modular. 