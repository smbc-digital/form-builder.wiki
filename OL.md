Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Typography) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  ListItems     |    string[] | ✔️  |  ❌ | List of OL values |


## OL example
![image](https://user-images.githubusercontent.com/35955528/84283784-553d8b80-ab33-11ea-8840-291a4802c1df.png)

```json
 {
    "Title": "Enter your street",
    "PageSlug": "street-search",
    "Elements": [
          {
            "Type": "ol",
            "Properties": {
              "ListItems": [
                "Ordered List Item 1",
                "Ordered List Item 2",
                "Ordered List Item 3"
              ]
            }
          },
      ]
    }
```