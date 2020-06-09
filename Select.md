## Related
* [Lookup Options](https://github.com/smbc-digital/form-builder/wiki/Lookup/)


|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Unique question id |
|  Label                   |     string  | ✔️  |  ❌ | Label associated with the search term  |
|  Hint                    |     string  | ❌  |  ❌ | hint which appears above the postcode input  |
|  Optional                |     bool    | ❌  |  true |  |
| CustomValidationMessage  |     string  | ❌  |    ❌    | Set a custom validation message for when user does not enter a postode) There is automatic validation there is not a valid postcode |
|  TargetMapping           |     string  | ❌  | ❌ | Used for custom object mapping when creating submit data |
|  StrongLabel             |     bool    | ❌  | false | Labels associated to inputs are strong |
|  LabelAsH1               |     bool    | ❌  | false | Display the inputs label as a h1 and not a label |
|  Options                 |     object  | ✔️  |  ❌   | Select options |

## Select examples
### DS Json for single select on a page:
```json
{
      "Title": "Select an option",
      "HideTitle": true,
      "PageSlug": "page-two",
      "Elements": [
        {
          "Type": "Select",
          "Properties": {
            "QuestionId": "select",
            "LabelAsH1": true,
            "Label": "Favourite day of the week",
            "Options": [
              {
                "Text": "Sunday",
                "Value": "sunday"
              }
          ]
      }
}
```

### DS Json for select:
```json
        {
          "Type": "Select",
          "Properties": {
            "QuestionId": "selectone",
            "Label": "Favourite day of the week",
            "StrongLabel": true,
            "Options": [
              {
                "Text": "Sunday",
                "Value": "sunday"
              }
            ]
          }
        }
 ```

### All possible properties example:
 ```json
        {
          "Type": "Select",
          "Properties": {
            "QuestionId": "selectone",
            "Label": "Favourite day of the week",
            "Hint":"select hint",
            "StrongLabel": true,
            "Optional": false,
            "Optional": true,
            "CustomValidationMessage": "Select your favorite day",
            "TargetMapping": "customer.DaysOfWeek",
            "LabelAsH1": true,

            "Options": [
              {
                "Text": "Sunday",
                "Value": "sunday"
              }
            ]
          }
        }
 ```