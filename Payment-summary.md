Refer to [UX Patterns](https://github.com/smbc-digital/Patterns/wiki/Pay) for information and mock ups for the pay pattern

**The payment summary page MUST have a slug of payment-summary**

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