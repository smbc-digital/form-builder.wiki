# Summary 

## Overview

This element displays a summary of the answers given. It displays a table of answers mapped to the element label

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  AllowEditing     |    bool     | ❌  |  false |  Determines whether to show the link to the form page for each question |

## Examples

### Example 1

Display summary of former answers with label

```json

 {
          "Type": "Summary",
          "Properties": {
            "AllowEditing" :  true
          }
},
```

Will show change for answer link

![summary-apples](https://user-images.githubusercontent.com/19569720/87683197-ae26c200-c778-11ea-9108-b128842d2dd6.png)

### Example 2

The below will show not show form answer link

```json

 {
          "Type": "Summary",
          "Properties": {
            "AllowEditing" :  false
          }
},
```

![summary-no-edit](https://user-images.githubusercontent.com/19569720/87683151-a109d300-c778-11ea-87ed-93bfa622e772.png)




