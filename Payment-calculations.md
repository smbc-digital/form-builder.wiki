## Payment configuration
Any form that processes a payment must have a payment configuration set up for each environment in the payment-config folder in S3. You can only use one of the payment types, you cannot use set in the same configuration.

### Static payment amount
Where a form only allows 1 item at a set cost to be ordered at a time, you can use the static amount in the payment-configuration. An example of this would be additional black bin.

### Example static payment configuration:
```json
{
  "formName": "pay-using-config",
  "PaymentProvider": "CivicaPay",
  "settings": {
    "accountReference": "123456",
    "amount": "1.20",
    "catalogueId": "F0",
    "description": "Pay using the config"
  }
}
```
*** 
### Complex payment calculations
Where a form allows 1 or more items to be ordered at a time, or where the cost is dependent on question answers, you should use the complex calculation that uses the forms Service API. An example of this would be pest control.

### Example complex calculation payment configuration:
```json
{
  "formName": "pay-using-service",
  "PaymentProvider": "CivicaPay",
  "settings": {
    "accountReference": "123456",
    "amount": "",
    "catalogueId": "F0",
    "description": "Pay using the service",
    "CalculationSlugs": [
        {
          "Environment": "local",
          "URL": "https://localhost:44399/api/v1/Pay/fake-cost",
          "AuthToken": "the auth token"
        }
      ]
   }
}
```