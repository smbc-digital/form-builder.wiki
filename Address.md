|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |   |
|  AddressProvider         |    enum     | ✔️  |  ❌ |   |
|  AddressLabel            |     string  | ✔️  |  ❌ |   |
|  SelectLabel             |     string  | ✔️  |  ❌ |   |
|  Hint                    |     string  | ❌  |  ❌ | hint which appears above the postcode input  |
|  SelectHint              |     string  | ❌  |  ❌ | hint which appears above the select input  |
|  AddressManualHint       |     string  | ❌  |  ❌ | hint which appears above the manual address inputs |
|  AddressManualLinkText   |     string  | ❌  |  I cannot find my address in the list |  |
|  Optional                |     bool    | ❌  |  true |  |
|  StockportPoscode        |     bool    | ❌  |  false |  |
| CustomValidationMessage  |     string  | ❌  |    ❌    | Set a custom validation message for when user does not enter a postode) There is automatic validation there is not a valid postcode |
|  SelectCustomValidationMessage        |     string | ❌  |❌  | Set a custom validation message for when user does not select an address from the dropdown |
|  TargetMapping           |     string  | ❌  | ❌ |  |
|  AdressIAG               |     string  | ❌  | You must live in Stockport. |  |
|  StrongLabel             |     bool    | ❌  | false |  |
|  MaxLength               |     int     | ❌  | 200   |  |
|  LabelAsH1               |     bool    | ❌  | false |  |

## Example DS Json for address

###  Address example:
```json
    {
      "Title": "What is your home address?",
      "PageSlug": "address",
      "HideBackButton": true,
      "Elements": [
        {
          "Type": "Address",
          "Properties": {
            "QuestionId": "address",
            "AddressProvider": "Fake",
            "StrongLabel": true,
            "SelectLabel": "Select an address",
            "AddressLabel": "Enter your postcode"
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

|  Key | Property                                                                     |
|------|------------------------------------------------------------------------------|
|  1   |    Page:Title                                                                |
|  2   |    Page:Button                                                               |
|  3   |    StockportPostcode              |
|  4   |    AddressLabel                   |
|  5   |    SelectLabel                    |
|  6   |    AddressManualLinkText          |
|  7   |    This IAG will only appear if the users search postcode returns 0 results  |

![info-manual](https://user-images.githubusercontent.com/35955528/84031572-d1966a00-a98d-11ea-9a16-f8e042fda812.png)
![info-search](https://user-images.githubusercontent.com/35955528/84031574-d22f0080-a98d-11ea-8317-0d6dae40e21a.png)
![info-select](https://user-images.githubusercontent.com/35955528/84031575-d2c79700-a98d-11ea-9af3-f52e6bdff3bc.png)
