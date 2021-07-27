## Lookup options

Options for checkbox, select or radio are defined as stated below.

|   | Checkbox  | Select  | Radio  |
|--------------------------|-------|-----------|----------------|
|  Text              |    ✔️  | ✔️  |  ✔️ |
|  Value                   |    ✔️ | ✔️  |  ✔️ |
|  Hint                   |     ✔️  | ❌  |  ✔️ |
|  Divider                |     ✔️  | ❌  |  ✔️ |

```json
"Options": [
    {
      "Text": "Learn a foreign language",
      "Value": "language",
      "Hint": "Ie: chinese, russian, romanian"
    },
    {
      "Text": "Start writing a book",
      "Value": "book"
    },
    {
      "Text": "Take a photography course",
      "Value": "photography"
    },
    {
      "Text": "Take a photography course",
      "Value": "photography",
      "Divider": "or"
    }
  ]
```

## Example with divider
![image](https://user-images.githubusercontent.com/35955528/91466574-3e334d80-e887-11ea-8154-01242c5b739a.png)

