# Radio

## Related
* [Lookup](https://github.com/smbc-digital/form-builder/wiki/Lookup/)

## Properties
   * <a name="radioprops">**Radio**</a>
        * Label (*string*) __*__
        * QuestionId (*string*) __*__
        * Options[*object*] __*__
            * Text (*string*) __*__
            * Value (*string*) __*__
        * CustomValidationMessage (*string*)
        * Hint (*string*)
        * Optional (*boolean*)
        * TargetMapping (*string*)

## Example Json

###  Radio JSON example:
 ```json
{
   "Type": "Radio",
   "Properties": {
     "QuestionId": "radButton",
     "Label": "Do you like things?",
     "Hint": "<strong>Things</strong> like this and that",
     "Optional": true,
     "Options": [
       {
         "Text": "Yes",
         "Value": "yes",
         "Hint": "<strong>This</strong> is an affirmative response."
       },
       {
         "Text": "No",
         "Value": "no",
         "Hint": "This is a negative response."
       }
     ]
}
```