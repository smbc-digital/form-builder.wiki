## Lookup options

Options for checkbox, select or radio are defined as stated below.

|   | Checkbox  | Select  | Radio  |
|--------------------------|-------|-----------|----------------|
|  Text              |    ✔️  | ✔️  |  ✔️ |
|  Value                   |    ✔️ | ✔️  |  ✔️ |
|  Hint                   |     ✔️  | ❌  |  ✔️ |
|  Divider                |     ✔️  | ❌  |  ✔️ |
|  Exclusive         |     ✔️  | ❌  |  ❌ |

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
      "Divider": "or",
      "Exclusive": true
    }
  ]
```

## Example radio with divider
![image](https://user-images.githubusercontent.com/35955528/91466574-3e334d80-e887-11ea-8154-01242c5b739a.png)

## Example checkbox with divider
![image](https://user-images.githubusercontent.com/20969276/127306298-51b08a32-ec80-4235-9f3e-6af022091205.png)

