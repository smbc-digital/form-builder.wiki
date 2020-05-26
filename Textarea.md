# Textarea

## Properties
   * <a name="textboxprops">**Textbox**</a>
        * Label (*string*) __*__
        * LabelAsH1 (*boolean*) For pages with a single question this should be true
        * QuestionId (*string*) __*__
        * CustomValidationMessage (*string*)
        * Hint (*string*)
        * MaxLength (*int*) (defaults to 200)
        * Optional (*boolean*) (defaults to false)
        * TargetMapping (*string*)
        * DisplayCharacterCount (*boolean*) (defaults to false)  

## Example Json

### Textarea JSON example:
```json
  {
    "Type": "Textarea",
    "Properties": {
      "Label": "Enter your issue",
      "QuestionId": "issueOne",
      "CustomValidationMessage": "Custom validation message",
      "Hint": "Hint text",
      "MaxLength": "2000",
      "Optional": false
    }
  }
```