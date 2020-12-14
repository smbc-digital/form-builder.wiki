# Link

## This allows the user to create a link button..
|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Text     | string| ✔️   |  ❌  |           |
|  Url      | string| ✔️   |  ❌  |           |
|  OpenInTab| bool  | ❌   |  true  |           |
|  ClassName| string| ❌   |  ❌  |           |

### Link Json example:
```json
{
  "Type": "link",
  "Properties": {
  "Text": "Go to the homepage",
  "Url": "https://www.stockport.gov.uk/",
  "OpenInTab": true,
  "ClassName": "govuk-button"
 }
}
```