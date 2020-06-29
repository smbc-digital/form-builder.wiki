Refer to [UX Patterns](https://github.com/smbc-digital/Patterns/wiki/Pay) for information and mock ups for the pay pattern

## Additional information
- **The page slug MUST be ```payment-summary```**
- **There must only be 1 payment summary per form**
- **There must be a payment configuration set up for this element to work, see [payment calculations](https://github.com/smbc-digital/form-builder/wiki/Payment-calculations) for more detailed information on how to calculate payment amounts**
- **Because the page content is the same for all forms, you cannot override the content. It is defined in the element itself so any changes will only need to be applied once**

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Unique question id |
|  CalculationSlugs        |    Array[object]  | ✔️  |  ❌ | The environment, URL, and AuthToken used to get the payment amount from the Service |

## Payment summary examples

### DS Json for payment summary:
```json
{
          "Type": "PaymentSummary",
          "Properties": {
            "QuestionId": "paymentAmount",
            "CalculationSlugs": [
              {
                "Environment": "local",
                "URL": "https://service-url",
                "AuthToken": "token"
              },
              {
                "Environment": "Int",
                "URL": "https://service-url",
                "AuthToken": "token"
              },
              {
                "Environment": "QA",
                "URL": "https://service-url",
                "AuthToken": "token"
              },
              {
                "Environment": "Staging",
                "URL": "https://service-url",
                "AuthToken": "token"
              },
              {
                "Environment": "Prod",
                "URL": "https://service-url",
                "AuthToken": "token"
              }
            ]
          }
        }
```