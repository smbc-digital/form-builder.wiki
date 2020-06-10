## Reusable
Reusable elements allow you to specify a pre-built element that will be imported and used with the form/

It should be valid on all element types.

### Lookup json example
```json
[
  {
    "Text": "Apples",
    "Value": "Apples",
    "Hint": "Golden Delicious are amazing"
  },
  {
    "Text": "Pear",
    "Value": "Pear"
  }
]
```

## Example Json
### Example with lookup data source
```json
{
                    "Type": "Checkbox",
                    "Lookup": "fruits",
                    "Properties": {
                        "Hint": "You can select <strong>more than one option</strong>",
                        "Label": "The options within this checkbox are located within an external template",
                        "QuestionId": "CheckBoxList"
                    }
                }
```

### Example with lookup data source and additonal form options
```json
{
             "Type": "Checkbox",
             "Lookup": "fruits",
             "Properties": {
                 "Hint": "You can select <strong>more than one option</strong>",
                 "Label": "The options within this checkbox are located within an external template",
                 "QuestionId": "CheckBoxList",
                 "Options": [
                  {
                      "Value": "apple",
                     "Text": "Apple"
                  }]
              }
}
```