
## Generating Reference Numbers ##

Form builder can provide reference numbers if required. At the moment this is provided by a basic reference number provider, in order for a form to generate numbers the `GenerateReferenceNumber`, `GeneratedReferenceNumberMapping` and `ReferencePrefix` values must be provided.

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

## Basic Reference Number Provider Setup ##



In AppConfig

"ValidReferenceCharacters": "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"