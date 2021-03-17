## Overview

Document download allows the user of the form to download a document containing their answers. A button is created on the success page for this.

***Important*** - Document download will not work unless you define a success page in the form json, and have a document type set.

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  DocumentDownload              |    boolean  |  ❌ |  false |  toggles whether a document download button will be shown on the success page  |
|  DocumentType              |    array[string] | ✔️ if DocumentDownload true |  ❌ |  determines the type of document created  |

## Putting document download in a form

### Syntax 

The Document Download properties are placed in the root node of the json
```json
{
  "FormName": "UI Breadcrumbs",
  "StartPageSlug": "page0",
  "DocumentDownload": true,
  "DocumentType": ["Txt"]
  "Pages": [
  ]
}
```