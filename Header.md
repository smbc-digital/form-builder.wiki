FormName is configured within the top level of the form DSL. Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Header) for styling information and reference images. The link is configured via the `StartPageUrl` property.

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  FormName              |    string   | ✔️  |  ❌ | Form name, displayed within header section |
|  StartPageUrl              |    string   | ✔️  |  ❌ | Url to the IAG start page of the form |

![image](https://user-images.githubusercontent.com/35955528/84911548-32b9ee00-b0b0-11ea-9ea6-f4c1ab51677c.png)

### FormJson Example:
```json
{
  "FormName": "Full Journey of Elements",
  "BaseURL": "address",
  "StartPageUrl": "https://www.stockport.gov.uk/start/form",
  "Pages": []
}
```