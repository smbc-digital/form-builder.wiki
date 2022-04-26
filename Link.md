# Link

## This allows the user to create a link button.
|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Text     | string| ✔️   |  ❌  |  text used for the link         |
|  Url      | string| ✔️   |  ❌  |  the url for the link         |
|  OpenInTab| bool  | ❌   |  true  | if the link should open in a new tab when clicked, this defaults to true but can be disabled          |
|  ClassName| string| ❌   |  ❌  |   Classes to apply if any to the link        |
|  DisplayRightChevron | bool| ❌   |  false  |   If the right chevron should be displayed **correct classnames must be proviced if enabled, check govuk design-system for classes**       |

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

### Link Json example with right chevron:
```json
{
  "Type": "link",
  "Properties": {
    "Text": "Start now",
    "Url": "https://www.stockport.gov.uk/",
    "OpenInTab": true,
    "ClassName": "govuk-button govuk-button--start",
    "DisplayRightChevron": true
 }
}
```


![image](https://user-images.githubusercontent.com/35955528/104187032-311a9380-540f-11eb-9ce9-3af8d69e51ac.png)