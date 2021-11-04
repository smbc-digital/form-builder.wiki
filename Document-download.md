## Overview

Document download allows the user of the form to download a document containing their previous answers. This can be created on any page.

***Important*** - Document download will not work on the first page

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId|    string |  ✔️ |  ❌ |  Unique question id allowed characters are [a-zA-Z] only  |
|  Text |    string |  ❌ |  Download {DocumentType} document |  Text describing the action the button performs  |
|  DocumentType              |    string | ✔️ |  ❌ |  determines the type of document created  |

## Document download examples
### DS Json for document download
```json
{
  "Type":"DocumentDownloadButton",
  "Properties":{
    "QuestionId": "docDownload",
    "DocumentType": "Txt"
  }
},
```