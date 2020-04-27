# Street

## Properties
  * <a name="Street">**Street**</a>
    * QuestionId (*string*) __*__
    * StreetProvider (*string*) __*__ (Fake or CRM)
    * StreetLabel (*string*) (Default: Search for a street)
    * SelectLabel (*string*) (Default: Street)
    * Hint (*string*) (Hint message when a user is searching for a street)
    * SelectHint (*string*) (Hint which appear above the select)
    * MaxLength (*string*) (Default: 200)
    * Optional (*boolean*) (Default: false)
    * TargetMapping (*string*)  

## Example Json

###  Address example:
```json
    {
          "Type": "Street",
          "Properties": {
            "QuestionId": "street-address",
            "StreetLabel": "Search for a street by name",
            "Hint": "e.g. 'Hibbert' or 'Hibbert Lane'",
            "SelectLabel": "Street",
            "StreetProvider": "CRM",
            "MaxLength": "20"
          }
    }
```