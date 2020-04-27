# Textarea

## Properties
   * <a name="textboxprops">**Textbox**</a>
        * Label (*string*) __*__
        * QuestionId (*string*) __*__
        * CustomValidationMessage (*string*)
        * Hint (*string*)
        * MaxLength (*int*) (defaults to 200)
        * Optional (*boolean*) (defaults to false)
        * TargetMapping (*string*)  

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