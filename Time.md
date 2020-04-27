# Time

## Properties
* <a name="Time">**Time**</a>
  * QuestionId (*string*) __*__
  * Label (*string*) __*__
  * Hint (*string*) 
  * ValidationMessageInvalidTime (*string*) 
  * CustomValidationMessage (*string*)
  * CustomValidationMessageAmPm (*string*)
  * Optional (*boolean*) defaults to false
  * TargetMapping (*string*)

## Example Json

###  Timeexample:
```json
{
          "Type": "TimeInput",
          "Properties": {
            "QuestionId": "timeid",
            "Label": "What time did it happen?",
            "Hint": "For example, 10:30 AM",
            "CustomValidationMessage": "This field is required",
            "ValidationMessageInvalidTime": "Enter a valid time",
            "CustomValidationMessageAmPm": "You must choose AM or PM"
          }

```