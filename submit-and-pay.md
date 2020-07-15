# Submit and Pay

This sends the from details to the Submit and Pay Web Service. The required fields

are 

- conditions: List<conditions>
- behaviourType: "SubmitAndPay"
- SubmitSlug: List<SubmitSlug>  The SubmitSlug will vary according to the environment

A SubmitSlug consists of

- Environment: string
- URL: string
- AuthToken : string
- callbackUrl: string

## Example

```json
"Behaviours": [
        {
          "conditions": [],
          "behaviourType": "SubmitAndPay",
          "SubmitSlugs": [
            {
              "Environment": "local",
              "URL": "https://localhost/api/v1/Home/Post",
              "AuthToken": "local-authtoken",
              "callbackUrl": "http://formsurl/serrvice/api/v1/Home/Post"
            },
            {
              "Environment": "Int",
              "URL": "http://int/formbuilderservice/api/v1/Home/Post",
              "AuthToken": "int-authtoken",
              "callbackUrl": "http://formsurl/serrvice/api/v1/Home/Post"
            },
            {
              "Environment": "QA",
              "URL": "http://qa/formbuilderservice/api/v1/Home/Post",
              "AuthToken": "qa-authtoken",
              "callbackUrl": "http://formsurl/serrvice/api/v1/Home/Post"
            },
            {
              "Environment": "Staging",
              "URL": "http://staging/formbuilderservice/api/v1/Home/Post",
              "AuthToken": "staging-authtoken",
              "callbackUrl": "http://formsurl/serrvice/api/v1/Home/Post"
            },
            {
              "Environment": "Prod",
              "URL": "http://prod/formbuilderservice/api/v1/Home/Post",
              "AuthToken": "prod-authtoken",
              "callbackUrl": "http://formsurl/serrvice/api/v1/Home/Post"
            }
          ]
```