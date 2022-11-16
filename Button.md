Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Button) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  ButtonId              |    string   | ✔️  |  ❌ |  Button id that is unique to the page (For Continue buttons, use the buttonId 'continue') |
|  Text                  |     string  | ❌  |  Continue/ Submit - for SubmitForm behaviour | Text describing the action the button performs  |
|  ClassName             |     string  | ❌  |  govuk-button | Adds class to the button, ie: govuk-button--secondary  |
|  Disabled              |     bool  | ❌  |  false | Disables the button  |
|  DisableOnClick        |     bool  | ❌  |  false | Disables the button after a user has clicked the button **NOTE: This is enabled on the initial lookup search pages and any page which has a SubmitForm or SubmitAndPay action type**  |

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
    "Disabled": false,
    "DisableOnClick": true
  }
}
```
