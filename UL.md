Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Typography) for styling information and reference images

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  ListItems     |    string[] | ✔️  |  ❌ | List of UL values |


## UL example
![image](https://user-images.githubusercontent.com/35955528/84283881-70100000-ab33-11ea-8f56-fd018f4cd15c.png)

```json
 {
    "Title": "Enter your street",
    "PageSlug": "street-search",
    "Elements": [
          {
            "Type": "ul",
            "Properties": {
              "ListItems": [
                "List Item 1",
                "List Item 2",
                "List Item 3"
              ]
            }
          },
      ]
    }
```