Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Inset-text) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Label     |    string | ❌  |  ❌ |  H2 within the inline alert  |
|  Text     |    string     | ❌  |  ❌ |  Text which appears beneath the label |


## Inline alert examples

### DS Json for inline alert

![image](https://user-images.githubusercontent.com/35955528/84283330-c4ff4680-ab32-11ea-98b3-30c0cb09d7da.png)

```json
 {
    "Title": "Enter your street",
    "PageSlug": "street-search",
    "Elements": [
         {
            "Type": "InlineAlert",
            "Properties": {
              "Label": "Inline alert with additional text",
              "Text": "This is some text"
            }
          },
          {
            "Type": "InlineAlert",
            "Properties": {
              "Label": "Inline alert without additional text"
            }
          },
      ]
    }
```