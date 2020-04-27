# Textbox

## Properties
   * <a name="textboxprops">**Textbox**</a>
        * Label (*string*) __*__
        * QuestionId (*string*) __*__
        * CustomValidationMessage (*string*)
        * Hint (*string*)
        * MaxLength (*int*) (defaulted to 200)
        * Optional (*boolean*) (defaults to false)
        * Regex (*string*) - The regex pattern to use
        * RegexValidationMessage (*string*) -  The validation message that appears if the input does not match the Regex pattern         (Default: Check the {Label} and try again)
        * TargetMapping (*string*)  
        
### Textbox JSON example (has to be a valid UK National Insurance Number):
```json
  {
    "Type": "Textbox",
    "Properties": {
      "QuestionId": "niNumber",
      "Label": "NI Number",
      "Hint": "e.g: AB123456Z",     
      "Optional": false,
      "MaxLength": 9,
      "Regex": "^[A-Za-z]{2}[0-9]{6}[A-Za-z]{1}$",
      "RegexValidationMessage": "Enter a valid NI Number",
      "TargetMapping": "customer.ninumber"
    }
  }
```