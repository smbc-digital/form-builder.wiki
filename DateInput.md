Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Date-input) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Unique question id |
|  Label                   |     string  | ✔️  |  ❌ | Label associated with the question  |
|  StrongLabel             |     bool    | ❌  |  true | Display 'Day/Month/Year' labels strongly  |
|  LabelAsH1               |     bool    | ❌  |  false | Display Label as h1 not a label (if this is set to true, HideTitle in the Page properties should also be set to true) |
|  Hint                    |     string  | ❌  |  ❌ | Hint which appears above the input  |
|  IAG                     |     string  | ❌  |  ❌ | Inset text to appear below the Label. **NOTE: Do not use both Hint and IAG, use only one** |
|  Optional                |     bool    | ❌  |  false |  |
|  RestrictFutureDate      |     bool    | ❌  |  false | Prevents user from entering a date in the future  | 
|  RestrictPastDate        |     bool    | ❌  |  false | Prevents user from entering a date in the past  |
|  RestrictCurrentDate     |     bool    | ❌  |  false | Prevents user from entering todays date  |
|  CustomValidationMessage |   string  | ❌  |  ❌ | Set a custom validation message for when user doesn't enter a date |
|  ValidationMessageInvalidDate | string | ❌ | ❌ | Set a custom validation message for when a user enters an invalid date |
|  ValidationMessageRestrictFutureDate | string | ❌ | ❌ | Set a custom validation message for when a user enters a date in the future |
|  ValidationMessageRestrictPastDate | string | ❌ | ❌ | Set a custom validation message for when a user enters a date in the past |
|  ValidationMessageRestrictCurrentDate | string | ❌ | ❌ | Set a custom validation message for when a user enters todays date |
|  UpperLimitValidationMessage | string | ❌ | ❌ | Set a custom validation message for when a user enters a year greater than the set upper limit |
|  TargetMapping | string | ❌ | ❌ | Used for custom object mapping when creating submit data ([more info about target mapping](https://github.com/smbc-digital/form-builder/wiki/Target-mapping))

## Date input examples

### DS Json for date input:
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