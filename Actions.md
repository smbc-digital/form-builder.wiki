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
* [Email](https://github.com/smbc-digital/form-builder/wiki/Actions)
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
|  URL     |    string     | ✔️  |  ❌ |  Url used to retrieve data from |
|  TargetQuestionId     |    string     | ✔️  |  ❌ |  QuestionId the data will be mapped to |
|  AuthToken     |    string | ❌  |  ❌ |  authtoken  |

## Example
```json
      "PageActions": [
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "URL": "https://localhost:44359/api/v1/Home",
            "AuthToken": "token",
            "TargetQuestionId": "mapPost"
          }
        },
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "URL": "https://localhost:44359/api/v1/Home/{{firstQuestion}}",
            "TargetQuestionId": "mapGet"
          }
        }
      ]
```


# Email

Retrieve external data action type allows you to perform a request to an endpoint to retrieve some additional data. The data returned is stored within the formanswers in the key specified in `TargetQuestionId`. It allows you to use the data within behaviours. 

Query strings can be specified within the URL and will be replaced at execution with the matching answer value, this can be done by specifying the questionId surrounded by '{' within the url

```
{{questionId}}
```


## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Type     |    enum     | ✔️  |  ❌ |  actions type |
|  URL     |    string     | ✔️  |  ❌ |  Url used to retrieve data from |
|  TargetQuestionId     |    string     | ✔️  |  ❌ |  QuestionId the data will be mapped to |
|  AuthToken     |    string | ❌  |  ❌ |  authtoken  |

## Example
```json
      "PageActions": [
        {
          "Type": "RetrieveExternalData",
          "Properties": {
            "URL": "https://localhost:44359/api/v1/Home",
            "AuthToken": "token",
            "TargetQuestionId": "mapPost"
          }
        },
      ]
```