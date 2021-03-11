## Dynamic Lookup

Dynamic Lookup allows you to fetch options (Value, Text, Hint) from an external service / API. 

## Step by step

* LookupQuestionIdQueryKey needs to match the QuestionId on the previous page.
* 
* 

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
                "Provider": "Fake",
                "URL": "",
                "AuthToken": ""
              }
            ]
          }
        },