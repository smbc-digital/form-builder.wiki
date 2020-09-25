Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Multiple-File-upload) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId |   string   |  ✔️ |  ❌ |  Unique question id |
|  Label |   string  |  ✔️ |  ❌ |  Label associated with the question |
|  LabelAsH1 |   bool  |  ❌ |  false |  Display Label as h1 not a label (if this is set to true, HideTitle in the Page properties should also be set to true) |
|  Hint                    |     string  | ❌  |  ❌ | Hint which appears above the file input **NOTE: There is some static text that is displayed by default which includes the accepted file types, the max file size and the total max file size**  |
|  IAG                     |     string  | ❌  |  ❌ | Inset text to appear below the Label. **NOTE: Do not use both Hint and IAG, use only one** |
|  TargetMapping | string | ❌ | ❌ | Used for custom object mapping when creating submit data ([more info about target mapping](https://github.com/smbc-digital/form-builder/wiki/Target-mapping)) |
|  AllowedFileTypes |  Array[string] | ❌ | [".png", ".jpg", ".jpeg", ".pdf", ".docx", ".doc", ".odt"] | Set the accepted file types |
|  MaxFileSize |  int |  ❌ | 23.5Mb | The maximum file size in Mb (the default value is the maximum accepted value) |
|  MaxCombinedFileSize |  int |  ❌ | 23.5Mb | The maximum combined file size in Mb (the default value is the maximum accepted value) |
|  PageSubmitButtonLabel|  string |  ❌ | Continue/Submit dependent on behaviour type | The label for the main action button) |

## File upload examples

###  DS Json for file upload:
**IMPORTANT** - you do not need to add a button element, this is included by default. You just need to set a value if you want anything other than Continue or Submit
```json
        {
          "Type": "MultipleFileUpload",
          "Properties": {
            "QuestionId": "fileUpload",
            "Label": "Accepted Files",
            "AllowedFileTypes": [ ".jpg", ".png", ".jpeg", ".doc", ".docx", ".pdf", ".rtf", ".html" ],
            "MaxFileSize": 5,
            "MaxCombinedFileSize": 23
          }
        }

```