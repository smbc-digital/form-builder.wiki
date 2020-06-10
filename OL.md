|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  ListItems     |    string[] | ✔️  |  ❌ | List of OL values |


## Ol example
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