# Textbox

## Properties
   * <a name="textboxprops">**Textbox**</a>
        * Label (*string*) __*__
        * LabelAsH1 (*boolean*) For pages with a single question this should be true
        * QuestionId (*string*) __*__
        * CustomValidationMessage (*string*)
        * Hint (*string*)
        * MaxLength (*int*) (defaulted to 200)
        * Optional (*boolean*) (defaults to false)
        * Regex (*string*) - The regex pattern to use
        * RegexValidationMessage (*string*) -  The validation message that appears if the input does not match the Regex pattern         (Default: Check the {Label} and try again)
        * TargetMapping (*string*)  
        * Numeric (*boolean*) (required to validate it as an numeric input)
        * Max (*string*) (maxium value in integer e.g '25')
        * Min (*string*) (maxium value in integer e.g '0')
        * Email (*boolean*) (required to validate it as an email address)
        * Postcode (*boolean*) (need this to validate it as a postcode e.g. L15 3HJ)
        * Telephone (*boolean*) (sets autofill for a phone number field to be "tel")
        * Purpose (*string*) (required for autocomplete fields; refer to [w3 for guidance](https://www.w3.org/TR/html52/sec-forms.html#autofilling-form-controls-the-autocomplete-attribute))


## Example Json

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

### Textbox Numeric example:
```json
  {
    "Type": "Textbox",
    "Properties": {
      "QuestionId": "howManyChildren",
      "Label": "How Many Children",
      "Hint": "3",
      "CustomValidationMessage": "The children should be between 0 and 20",
      "Optional": false,
      "Max": 20,
      "Min": 0,
      "Numeric": true
    }
  }
```


### Textbox Email example:
```json
  {
    "Type": "Textbox",
    "Properties": {
      "QuestionId": "emailAddress",
      "Label": "Email address",
      "Hint": "ie: someone@example.com",
      "CustomValidationMessage": "Check the email address and try again",
      "Email": true,
      "Purpose": "email"
    }
  }
```

### Textbox Postcode example:
```json
  {
    "Type": "Textbox",
    "Properties": {
      "QuestionId": "postcode",
      "Label": "Postcode",
      "Postcode": true,
      "Purpose": "postal-code"
    }
  }
```

### Textbox Stockport postcode example:
```json
  {
    "Type": "Textbox",
    "Properties": {
      "QuestionId": "stopckportPostcode",
      "Label": "Postcode",
      "StockportPostcode": true,
      "Purpose": "postal-code"
    }
  }
```

### Textbox Phone Number example:
```json
  {
    "Type": "Textbox",
    "Properties": {
      "QuestionId": "phoneNumber",
      "Label": "Phone Number",
      "Tel": true,
      "Purpose": "tel"
    }
  }
```