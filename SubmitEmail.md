# Submit Email

## Overview
SubmitEmail submits a form to an email address

The syntax is:

- BehaviourType: "SubmitEmail"
- conditions: List<conditions>
- SubmitSlugs: List<SubmitSlug>

SubmitEmail Slug has the following properties:

-  Environment: string,
- URL: string (absolute URL of service)
- AuthToken: string (authorization token)
- Type(optional): string (type of authorization)



## Example

The below behaviour submits a form to 
```json
 "Behaviours": [
        {
          "conditions": [],
          "behaviourType": "SubmitEmail",
          "SubmitSlugs": [
            {
              "Environment": "local",
              "URL": "https://localhost:44379/api/v1/Home",
              "AuthToken": "localhostToken"
            },
            {
              "Environment": "Int",
              "URL": "https://int-form-builder-url/api/v1/Home",
              "AuthToken": "int-authtoken"
            },
            {
              "Environment": "QA",
              "URL": "https://qa-form-builder-url/api/v1/Home",
              "AuthToken": "qa-authtoken"
            },
            {
              "Environment": "Stage",
              "URL": "https://stage-form-builder-url/api/v1/Home",
              "AuthToken": "stage-authtoken"
            },
            {
              "Environment": "Prod",
              "URL": "https://prod-form-builder-url/api/v1/Home",
              "AuthToken": "prod-authtoken"
            }
          ]
        }
      ]
```

## Setting up the email address

The email to and subject is set up in the emailconfigutation.json in the email-config folder in the dsl folder

```json

  {
    "formName": [ "form-name-1", "form-name-2" ],
    "to": [ "emailaddress1@domain", ""emailaddress2@domain"],
    "subject": "Subject"
  }
]
```