Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Text-area) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Unique question id allowed charatcers are [a-zA-Z] only  |
|  Label                   |     string  | ✔️  |  ❌ | Label associated with the question  |
|  StrongLabel             |     bool    | ❌  |  true | Display label strongly  |
|  LabelAsH1               |     bool    | ❌  |  false | Display Label as h1 not a label (if this is set to true, HideTitle in the Page properties should also be set to true) |
|  CustomValidationMessage |    string   | ❌  |  ❌ | Set a custom validation message for when user doesn't complete the input |
|  Warning                 |     string  | ❌  |  ❌ | Warning which appears above the input **NOTE:** Only use ***one*** of Warning, Hint or IAG |
|  Hint                    |     string  | ❌  |  ❌ | Hint which appears above the input **NOTE:** Only use ***one*** of Warning, Hint or IAG  |
|  IAG                     |     string  | ❌  |  ❌ | Inset text to appear below the Label. **NOTE:** Only use ***one*** of Warning, Hint or IAG |
|  MaxLength  |  int | ❌ | 200 | The maximum length of the input value |
|  Optional  |  bool | ❌ | false |  |
|  OptionalIf              |  [Condition](https://github.com/smbc-digital/form-builder/wiki/Conditions)  | ❌  |  ❌ | A condition that can be used to determine if the element is optional by comparing it to an earlier answer |
|  TargetMapping  |  string |  ❌ |  ❌ |  TargetMapping | string | ❌ | ❌ | Used for custom object mapping when creating submit data ([more info about target mapping](https://github.com/smbc-digital/form-builder/wiki/Target-mapping)) |
|  DisplayCharacterCount | bool | ❌ | false | Displays a countdown of the remaining characters available |
| Spellcheck | bool | ❌ | true | Can be used to enable browser spellchecking (refer to [Govuk Design System](https://design-system.service.gov.uk/components/text-input/#how-and-when-to-spellcheck-a-user-s-input) for when to use this) |
|  SummaryLabel |     string |  ❌  | ❌ | Change the label associated with this input on the summary |

## Textarea examples

### DS Json for textarea:
```json
  {
    "Type": "Textarea",
    "Properties": {
      "Label": "Enter your issue",
      "LabelAsH1": true,
      "QuestionId": "issueOne",
      "CustomValidationMessage": "Custom validation message",
      "Hint": "Hint text",
      "MaxLength": "2000",
      "Optional": true,
      "DisplayCharacterCount": true
    }
  }
```