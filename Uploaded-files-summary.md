## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Text              |    string   | ✔️  |  ❌ |  P text shown above the summary section |
|  FileUploadQuestionIds       |    string[]     | ✔️  |  ❌ |  The file upload question is used to populate the files summary |

## Address examples

### DS Json for address:
```json
    {
      "Title": Upload your files",
      "HideBackButton": true,
      "Elements": [
         {
              "Type": "UploadedFilesSummary",
              "Properties": {
                  "Text": "You've uploaded:",
                  "DisplayQuestionIds": [ "file-question-id", "file-question-id-two" ]
              }
         },
        {
          "Type": "Button",
          "Properties": {
            "ButtonId": "nextStep",
            "Text": "Continue"
          }
        }
      ]
```


![image](https://user-images.githubusercontent.com/35955528/96272213-b71c6f00-0fc5-11eb-91d0-fb6a1047dea1.png)
