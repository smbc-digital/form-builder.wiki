## Dynamic Lookup

Dynamic Lookup allows you to fetch options (Value, Text, Hint, ConditionalElementId) from an external service / API. 

## Step by step

1. "Lookup" value needs to be 'dynamic' on the Element Object, below "Type". Valid for Checkbox / Radio / Select element types.

2. The "Lookup" object needs to be set to include EnvironmentName, Provider, URL, and AuthToken object for each valid environment. ( Environments set through the [EnvironmentAvailabilities](https://github.com/smbc-digital/form-builder/wiki/Availability) options )

3. The URL property in the environment based Lookup object, contains a parameter of your choosing, taking the value from a previous {{QuestionId}} that is interpolated through a double curly-brace.
    see example below.

### Lookup json example
```json
  "Pages": [
    {
      "Title": "Page One",
      "PageSlug": "page-one",
      "Elements": [
        {
          "Type": "Select / TextBox / etc.",
          "Properties": {
            "QuestionId": "dynamicLookupQuery"


    },
    {
          "Type": "Checkbox / Radio / Select",
          "Lookup": "dynamic",
          "Properties": {
            "QuestionId": "ListOfDynamicOptions",
            "LookupSource": [
              {
                "EnvironmentName": "local / Int / QA / Prod",
                "Provider": "Fake / Json / etc.",
                "URL": "https://myservice/api/v1/Lookup?query={{dynamicLookupQuery}}",
                "AuthToken": "efelnlknlklili2878oijlkjlklk"
              }
            ]
          }
        },