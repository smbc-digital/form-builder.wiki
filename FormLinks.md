# Links
## Change search is a link on the address/street/organisation search. It allows users to type in another search if they are not happy with the previous one.
***
## **Document download** is a link which will allow users to download a document with the form answers.
|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  DocumentType     |    enum   | ✔️  |  ❌ |  Document download type. It can be either Txt or Unknown |
|  DocumentDownload |    bool   | ✔️  |  false |   |

### Document download DS Json example:
```json
{
"FormName": "Document download example",
  "BaseURL": "document-download-example",
  "StartPageSlug": "page1",
  "DocumentDownload": true,
  "DocumentType": [
    "Txt"
  ]
}
```