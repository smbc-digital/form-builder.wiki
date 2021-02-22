
## Generating Reference Numbers ##

Form builder can provide reference numbers if required. This is provided by a basic reference number provider implementation, in order for a form to generate numbers the `GenerateReferenceNumber`, `GeneratedReferenceNumberMapping` and `ReferencePrefix` values must be provided.

For example:

 ```json
  {
        "FormName": "",
        "BaseURL": "",
        "StartPageUrl": "",
        "FirstPageSlug": "",
        "GenerateReferenceNumber": true,
        "GeneratedReferenceNumberMapping": "CaseReference",
        "ReferencePrefix": "TEST-",
    }
 ```

Reference number will be generated and added to form and pre-submit, this will use the `GeneratedReferenceNumberMapping` in the submitted answers, the generated portion of the reference number will be prefixed with the `ReferencePrefix`, in the example above a submission could look like;

```json
{
  "CaseReference": "TEST-A1b2C3",
  ... other form answers
}
```

**PLEASE NOTE - There is the possibility of generating duplicate reference numbers, it's wise to check the generated number hasn't been used previously.**

## Basic Reference Number Provider Implementation Setup ##

You can specify the characters to be used for reference generation in `AppConfig` in the `ValidReferenceCharacters` options the default is as below.

```json
"ValidReferenceCharacters": "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
```

Assuming 8 random characters, this gives 218,340,105584896 (over 218 trillion) possible combinations, this can be increased by adding more characters or increasing the number of characters used in a reference number.

## Implementing a new reference number provider ##

A new implementation which used other more complex or database driven reference number generation can be created by implementing the `IReferenceNumberProvider` implementation, this only has a single method `string GetReference(string prefix, int length)`.

Register this in the application startup.

services.AddTransient<IReferenceNumberProvider, MyNewReferenceNumberProvider>();

