# Link

## This allows the user to create a link button.
|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Text     | string| ✔️   |  ❌  |  text used for the link         |
|  Url      | string| ✔️   |  ❌  |  the url for the link         |
|  OpenInTab| bool  | ❌   |  true  | if the link should open in a new tab when clicked, this defaults to true but can be disabled          |
|  ClassName| string| ❌   |  ❌  |   Classes to apply if any to the link        |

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