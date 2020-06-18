## When to use inbound values and what is it?

Inbound values is used when data from an external source will be provided to formbuilder on a post action, This allows us to map the inbound values to a related questionId.

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  IncomingValues            |    object[]   | ✔️  |  ❌ | Form name, displayed within header section |

## IncomingValues
|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId            |    string   | ✔️  |  ❌ | QuestionId inbound value is being mapped to |
|  Name            |    string   | ✔️  |  ❌ | id of inbound value |

### FormJson Example:
```json
{
    "FormName": "Full Journey of Elements",
    "Pages": [
        {
            "Title": "page1",
            "PageSlug": "page-one",
            "Elements": [],
            "Behaviours": [],
            "IncomingValues": [
                {
                    "QuestionId": "map.lat",
                    "Name": "lng"
                },
                {
                    "QuestionId": "map.lng",
                    "Name": "lat"
                },
                {
                    "QuestionId": "data",
                    "Name": "info"
                }
            ]
        }
    ]
}
```
