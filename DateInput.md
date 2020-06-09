|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Unique question id |
|  Label                   |     string  | ✔️  |  ❌ | Label associated with the question  |
|  Hint                    |     string  | ❌  |  ❌ | Hint which appears above the input  |
|  Optional                |     bool    | ❌  |  true |  |
|  RestrictFutureDate      |     bool    | ❌  |  false | Prevents user from entering a date in the future  | 
|  RestrictPastDate        |     bool    | ❌  |  false | Prevents user from entering a date in the past  |
|  RestrictCurrentDate     |     bool    | ❌  |  false | Prevents user from entering todays date  |
|  CustomValidationMessage |   string  | ❌  |  ❌ | Set a custom validation message for when user doesn't enter a date |
|  ValidationMessageInvalidDate | string | ❌ | ❌ | Set a custom validation message for when a user enters an invalid date | 

# DateInput

## Properties
  * <a name="DateInputprops">**DateInput**</a>
    
    * RestrictPastDate (*boolean*) (Defaults to false. If true, it will prevent users entering a date in the past)
    * RestrictCurrentDate (*boolean*) (Defaults to false. If true, it will prevent users entering today's date)
    * CustomValidationMessage (*string*) (Set a custom validation message for when a user doesn't input a date)
    * ValidationMessageInvalidDate (*string*) (Set a custom validation message for when a user enters an invalid date)
    * ValidationMessageRestrictFutureDate (*string*) (Set a custom validation message for when a user enters a date in the future)
    * ValidationMessageRestrictPastDate (*string*) (Set a custom validation message for when a user enters a date in the past)
    * ValidationMessageRestrictCurrentDate (*string*) (Set a custom validation message for when a user enters today's date)
    * UpperLimitValidationMessage (*string*) (Set a custom validation message for when a user enters the year greater than 100 years           from today)
    * TargetMapping (*string*)  

## Example Json

### Image JSON example:
```json
    {
        "Type": "DateInput",
        "Properties": {
            "QuestionId": "passportIssued",
            "Label": "When was your passport issued?",
            "Hint": "For example, 12 11 2007",
            "RestrictFutureDate": true,
            "RestrictCurrentDate": true,
            "CustomValidationMessage": "A date is required, please enter a date",
            "ValidationMessageRestrictFutureDate": "Date in the future not allowed, please enter a date in the past",
            "ValidationMessageRestrictCurrentDate": "Today's date not allowed, please enter a date in the past",
            "UpperLimitValidationMessage": "Year upper limit set to 2120"
        }
    }
```