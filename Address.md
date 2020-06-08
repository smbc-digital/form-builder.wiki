# Address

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
| CustomValidationMessage  |     string  | ❌  |        | Set a custom validation message for when user does not enter a postode) There is automatic validation there is not a valid postcode |
|  SelectCustomValidationMessage        |     string | ❌  |  | Set a custom validation message for when user does not select an address from the dropdown |
|  TargetMapping           |     string  | ❌  |  |  |
|  AdressIAG               |     string  | ❌  | You must live in Stockport. |  |
|  StrongLabel             |     bool    | ❌  |  |  |


## Example Json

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

![info-search](https://user-images.githubusercontent.com/35955528/83885525-61de7000-a73e-11ea-8222-4c01f38a7c47.png)
![info-select](https://user-images.githubusercontent.com/35955528/83885713-a538de80-a73e-11ea-8b1d-72b8ea0108a1.png)
![info-manual](https://user-images.githubusercontent.com/35955528/83885709-a4a04800-a73e-11ea-8187-51592b4ac823.png)

