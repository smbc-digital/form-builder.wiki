It's possible to build a library of consistent elements that can used in multiple forms. These use a special element called "Reusable".

Similar to a resuable lookup they allow to specify and reference element, this element will be substituted for the specified reusable elements when the form schema is loaded.

Reusable elements can contain references to lookups, so for example you could create a reusable element that specifies all the information surrounding a dropdown list (label, hint, validations etc.) but have the list content specified in the lookup.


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

### Example form with reusable element
```json
        {
          "Type": "Reusable",
          "Properties": {
            "QuestionId": "firstName"
          },
          "ElementRef": "email"
        },
```