Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/File-upload) for styling information and reference images

## File upload examples

###  DS Json for document upload:
```json
    {
      "Title": "Success",
      "PageSlug": "success",
      "BannerTitle": "We've received your files",
      "LeadingParagraph": "Thanks for sending us your documents",
      "HideBackButton": true,
      "Elements": [
        {
          "Type": "p",
          "Properties": {
            "Text": "You'll also receive an email with this information and a link to upload your documents."
          }
        },
        {
          "Type": "documentUpload",
          "Properties": {}
        }
      ]
    }

```