Actions allow you to specify actions which are performed on a page or form bases. These actions run on the `POST` action if attached to a page, or on successful submission of the form if attached to the form.

These are configured within `FormActions`, if to be executed on successful submission or within `PageActions` if for a page
```json
{
  "FormName": "Form actions",
  "FormActions": [],
   "Pages": [
    {
      "PageSlug": "page-one",
      "PageActions": []
    }]
}
```

* [Retrieve External Data](https://github.com/smbc-digital/form-builder/wiki/Actions#retrieve-external-data)
* [Email](https://github.com/smbc-digital/form-builder/wiki/Actions#email)
* [Validate](https://github.com/smbc-digital/form-builder/wiki/Actions#validate)
* [SMS](#) (coming soon...)

# Retrieve External Data

Retrieve external data action type allows you to perform a request to an endpoint to retrieve some additional data. The data returned is stored within the formanswers in the key specified in `TargetQuestionId`. It allows you to use the data within behaviours. 

Query strings can be specified within the URL and will be replaced at execution with the matching answer value, this can be done by specifying the questionId surrounded by '{' within the url

```
{{questionId}}
```


## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Type     |    enum     | ✔️  |  ❌ |  actions type |
|  PageActionSlugs  |  List<PageActionSlug>   | ✔️  | ❌ | One object per env containing URL, AuthToken, and Env name
|  URL     |    string     | ✔️  |  ❌ |  Url used to retrieve data from |
|  Env     |    string     | ✔️  |  ❌ |  Environment name
|  AuthToken     |    string | ❌  |  ❌ |  Authtoken  |
|  TargetQuestionId     |    string     | ✔️  |  ❌ |  QuestionId the data will be mapped to |

## Example
```json
"PageActions": [
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "PageActionSlugs": [
              {
                "Environment": "local",
                "URL": "https://localhost:44359/api/v1/Home",
                "AuthToken": "authtoken"
              }
            ],
            "TargetQuestionId": "mapPost"
          }
        },
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "PageActionSlugs": [
              {
                "Environment": "local",
                "URL": "https://localhost:44359/api/v1/Home/{{firstQuestion}}",
                "AuthToken": "authtoken"
              }
            ],
            "TargetQuestionId": "mapGet"
          }
        }
      ]
```


# Email

Email action type allows you to configured a basic email which can be sent to a specified email address

To use an email address entered from a page, you can specify the questionId required and on execution of action the value collected will be used, this can be achieved by specifying the `questiondID` surrounded by {{

```
{{questionId}}
```


## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Type     |    enum     | ✔️  |  ❌ |  actions type |
|  To     |    string     | ✔️  |  ❌ |  email address is being sent to |
|  From     |    string     | ✔️  |  ❌ |  email address to be sent from |
|  Content     |    string | ✔️  |  ❌ |  email content  |
|  Subject     |    string | ✔️  |  ❌ |  email subject  |

## Example
```json
"PageActions": [
  {
    "Type": "UserEmail",
    "Properties": {
      "To": "email.address@stockport.gov.uk, {{primaryEmailAddress}}, {{secondaryEmailAddress}}",
      "From": "noreply@stockport.gov.uk",
      "Content": "<h1>Thank you for contacting us</h1>",
      "Subject": "Email subject"
    }
  }
]
```
# Validate Case Reference

Retrieve external data action type allows you to perform a request to an endpoint to retrieve some additional data. The data returned is stored within the formanswers in the key specified in `TargetQuestionId`. It allows you to use the data within behaviours. 

Query strings can be specified within the URL and will be replaced at execution with the matching answer value, this can be done by specifying the questionId surrounded by '{' within the url

```
{{questionId}}
```


## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Type     |    enum     | ✔️  |  ❌ |  actions type |
|  PageActionSlugs  |  List<PageActionSlug>   | ✔️  | ❌ | One object per env containing URL, AuthToken, and Env name
|  URL     |    string     | ✔️  |  ❌ |  Url used to retrieve data from |
|  Env     |    string     | ✔️  |  ❌ |  Environment name
|  AuthToken     |    string | ❌  |  ❌ |  Authtoken  |
|  TargetQuestionId     |    string     | ✔️  |  ❌ |  QuestionId the data will be mapped to |

## Example
```json
"PageActions": [
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "PageActionSlugs": [
              {
                "Environment": "local",
                "URL": "https://localhost:44359/api/v1/Home",
                "AuthToken": "authtoken"
              }
            ],
            "TargetQuestionId": "mapPost"
          }
        },
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "PageActionSlugs": [
              {
                "Environment": "local",
                "URL": "https://localhost:44359/api/v1/Home/{{firstQuestion}}",
                "AuthToken": "authtoken"
              }
            ],
            "TargetQuestionId": "mapGet"
          }
        }
      ]
```