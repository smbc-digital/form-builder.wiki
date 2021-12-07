# Summary 

This element displays a summary of the answers given. It displays a table of answers mapped to the element label

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  AllowEditing     |    bool     | ❌  |  false |  Determines whether to show the link to the form page for each question |
|  Sections     |    Array[Section]    | ❌  |  [] |  Allow you to split up the summary into sections |

## Section object

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Title        |    string | ✔️  |  '' |  The title for the summary section |
|  Pages        |    Array[string]    | ✔️  |  [] |  The page slugs which you want to be grouped under the section title. |

The example below would group `page-one`, `page-two` in one section and `page-three` in a serperate section.

```json
{
    "Title": "Section one",
    "Pages": [
        "page-one",
        "page-two"
    ]
},
{
    "Title": "Section two",
    "Pages": [
        "page-three"
    ]
}
```
## Summary examples

### DS Json for summary with editing:

```json

 {
          "Type": "Summary",
          "Properties": {
            "AllowEditing" :  true
          }
},
```

**NOTE** - The 'change' links will always be styled as 'visited links' as they are links to form pages already visited during the user journey.

![summary-apples](https://user-images.githubusercontent.com/19569720/87683197-ae26c200-c778-11ea-9108-b128842d2dd6.png)

### DS Json for summary without editing:

```json

 {
          "Type": "Summary",
          "Properties": {
            "AllowEditing" :  false
          }
},
```

![summary-no-edit](https://user-images.githubusercontent.com/19569720/87683151-a109d300-c778-11ea-87ed-93bfa622e772.png)


## Json for summary with sections

```json

 {
          "Type": "Summary",
          "Properties": {
            "AllowEditing" :  true,
            "Sections": [
                 {
                       "Title": "Personal details",
                       "Pages": [
                             "name",
                             "dob"
                        ]
                 },
                 {
                       "Title": "Application details",
                       "Pages": [
                              "previous-application"
                        ]
                 }
             ]
          }
}
```


![Screen Shot 2021-04-15 at 13 37 59-fullpage](https://user-images.githubusercontent.com/35955528/114711270-abb4c100-9d26-11eb-8fd4-dfbde14983ff.png)
