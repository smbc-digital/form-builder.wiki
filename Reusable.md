Reusable elements allow you to specify a pre-built element that will be imported and used with the form/

It should be valid on all element types.

### Reusable Element json example (email.json)
```json
{
  "Type": "Textbox",
  "Properties": {
    "Label": "Email",
    "Email": true,
    "Optional": true
  }
}
```

## Example Json
### Example with lookup data source
```json
        {
          "Type": "Reusable",
          "Properties": {
            "QuestionId": "firstName"
          },
          "ElementRef": "email"
        },
```