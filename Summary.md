# Summary 

## Overview

This element displays a summary of the answers given. It displays a table of answers mapped to the element label

## Examples

### Example 1

Display summary of former answers with label

```json

 {
          "Type": "Summary",
          "QuestionId": "yourAnswers",
          "Properties": {
            "AllowEditing" :  true
          }
},
```

Will show change for answer link


### Example 2

The below will show not show form answer link

```json

 {
          "Type": "Summary",
          "QuestionId": "yourAnswers",
          "Properties": {
            "AllowEditing" :  false
          }
},
```





