Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Button) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  ButtonId              |    string   | ✔️  |  ❌ |  Unique button id |
|  Text                  |     string  | ❌  |  Continue/ Submit - for SubmitForm behaviour | Text describing the action the button performs  |
|  ClassName             |     string  | ❌  |  govuk-button | Adds class to the button, ie: govuk-button--secondary  |
|  Disabled              |     bool  | ❌  |  false | Disables the button  |

## Button examples
### DS Json for button:
```json
{
  "Title": "Your hobbies",
  "PageSlug": "your-hobbies",
  "Elements": [
    {
      "Type": "Button",
      "Properties": {
        "ButtonId": "nextStep"
      }
    }
  ]
}
```

### All possible properties example:
```json
{
  "Type": "Button",
  "Properties": {
    "ButtonId": "nextStep",
    "Text": "Custom text",
    "ClassName": "govuk-button--warning",
    "Disabled": false
  }
}
```
