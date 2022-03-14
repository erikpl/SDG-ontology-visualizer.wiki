Since the connection to cellar can be time-consumming we download all the document metadata in advance and extract it from the ~1MB xml files.
The data is put into a JSON file:

```JS
{
    "documents": [{
        "id": "string", // NOTICE.WORK.ID_CELEX.VALUE
        "languages": [{
            "id": "string", // NOTICE.EXPRESSION.URI.IDENTIFIER
            "language": "string", // NOTICE.EXPRESSION.EXPRESSION_USES_LANGUAGE.IDENTIFIER
            "title": "string", // NOTICE.EXPRESSION.EXPRESSION_TITLE.VALUE
            "formats": [{
                "id": "string", // NOTICE.EXPRESSION.EXPRESSION_MANIFESTED_BY_MANIFESTATION.URI.IDENTIFIER -> NOTICE.MANIFESTATION.URI.IDENTIFIER
                "type": "string", // NOTICE.MANIFESTATION.MANIFESTATION_TYPE.VALUE 
                "url": "string"   // NOTICE.MANIFESTATION.MANIFESTATION_HAS_ITEM.URI.VALUE
            }]
        }]
    }],
    languages: [{
        id: "string", // NOTICE.EXPRESSION.EXPRESSION_USES_LANGUAGE.IDENTIFIER
        uri: "string", // NOTICE.EXPRESSION.EXPRESSION_USES_LANGUAGE.URI.VALUE
        name: "string" // NOTICE.EXPRESSION.EXPRESSION_USES_LANGUAGE.PREFLABEL
    }]
}
```