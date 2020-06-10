|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Text     |    enum     | ✔️  |  ❌ |  Text value for element |

## P example

```json
 {
    "Title": "Enter your street",
    "PageSlug": "street-search",
    "HideTitle": true,
    "Elements": [
     {
        "Type": "p",
            "Properties": {
              "Text": "Lorem Ipsum is simply dummy text of the printing and typesetting industry."
            }
          }
      ]
    }
```