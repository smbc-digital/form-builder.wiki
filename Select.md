# Select

## Related
* [Lookup](https://github.com/smbc-digital/form-builder/wiki/Lookup/)

## Properties
   * <a name="radioprops">**Radio**</a>
        * Label (*string*) __*__
        * QuestionId (*string*) __*__
        * Options[*object*] __*__
            * Text (*string*) __*__
            * Value (*string*) __*__
            * Hint (*string*)
        * CustomValidationMessage (*string*)
        * Hint (*string*)
        * Optional (*boolean*)
        * TargetMapping (*string*)  

## Example Json

###  SelectJSON example:
 ```json
{
          "Type": "Select",
          "Properties": {
            "QuestionId": "select",
            "Label": "Favourite day of the week",
            "Hint": "This is the <strong> hint </strong>",
            "CustomValidationMessage": "Awooga",
            "Optional": false,
            "Options": [
              {
                "Text": "Sunday",
                "Value": "sunday"
              },
              {
                "Text": "Monday",
                "Value": "monday"
              },
              {
                "Text": "Tuesday",
                "Value": "tuesday"
              },
              {
                "Text": "Wednesday",
                "Value": "wednesday"
              },
              {
                "Text": "Thursday",
                "Value": "thursday"
              },
              {
                "Text": "Friday",
                "Value": "friday"
              },
              {
                "Text": "Saturday",
                "Value": "saturday"
              }
            ]
          }
        }
 ```