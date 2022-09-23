# Lookup

The 'Lookup' property work along side with Retrieve External Data to allows you to retrieve previous form answers.

To retrieve previous form answers, you need to add the 'Lookup' property follow by '#' and 'TargetQuestionid' ( see below ).

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Lookup    |    string     | ❌  |  ❌ |  value must start with #{TargetQuestionid} |


## Example

```previous page json
"PageActions": [
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "TargetQuestionId": "isValidLookup",
            "HttpActionType": "Post",
            "PageActionSlugs": [
              {
                "Environment": "local",
                "URL": "https://localhost:44399/api/v1/AdditionalBin?isValid={{radio}}",
                "AuthToken": "TestToken"
              }
            ]
          }
        }
```current page json
"Elements": [
        {
          "Type": "Checkbox",
          "Lookup": "#isValidLookup",
          "Properties": {
            "Label": "Select your choices",
            "QuestionId": "whatBin",
          }
        }
```