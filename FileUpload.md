|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId |   string   |  ✔️ |  ❌ |  Unique question id |
|  Label |   string  |  ✔️ |  ❌ |  Label associated with the question |
|  TargetMapping | string | ❌ | ❌ | Used for custom object mapping when creating submit data ([more info about target mapping](https://github.com/smbc-digital/form-builder/wiki/Target-mapping)) |
|  AllowedFileTypes |  Array[string] | ❌ | [".png", ".jpg", ".jpeg", ".pdf", ".docx", ".doc", ".odt"] | Set the accepted file types |
|  MaxFileSize |  string |  ❌ | 

# FileUpload

## Properties
* <a name="FileUpload">**FileUpload**</a>
  * QuestionId (*string*) __*__
  * Label (*string*) __*__
  * TargetMapping (*string*)
  * AllowedFileTypes (*Array[string]*) (Default: .png", .jpg", .jpeg, .pdf, .docx, .doc, .odt)
  * MaxFileSize (*string*) in Mb
  * Optional (*boolean*) defaults to false

## Example Json

###  FileUpload:
```json
        {
          "Type": "FileUpload",
          "Properties": {
            "QuestionId": "fileUpload",
            "Label": "Upload",
            "TargetMapping": "customer.file",
            "AllowedFileTypes": [ ".jpg", ".png" ],
            "MaxFileSize": "50"
          }

```