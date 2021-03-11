## Dynamic Lookup

Dynamic Lookup allows you to fetch options (Value, Text, Hint) from an external service / API. 

## Step by step

1. * LookupQuestionIdQueryKey needs to match the QuestionId on the previous page .

2. * The lookup value needs to be 'dynamic'. Valid for Checkbox / Radio / Select.

3. * The lookup object needs to be set to include EnvironmentName, Provider, URL, and AuthToken.

### Lookup json example
```json
   {
          "Type": "Checkbox / Radio / Select",
          "Lookup": "dynamic",
          "Properties": {
            "QuestionId": "QuestionId",
            "LookupQuestionIdQueryKey": "dynamicLookupQuery",
            "Lookup": [
              {
                "EnvironmentName": "local / Int / QA / Prod",
                "Provider": "Fake / FakeWaste",
                "URL": "",
                "AuthToken": ""
              }
            ]
          }
        },