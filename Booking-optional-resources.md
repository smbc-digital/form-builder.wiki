## Optional resources

Optional Resources property expects an array of BookingResource object which requires a ResourceId and Quanity supplied

## Optional Resource object

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  ResourceId |   Guid |  ✔️ |  ❌ |  Id for Resource |
|  Quantity |   int |  ✔️ |  ❌ |  Quantity |


```json
{
   "Type": "Booking",
   "Properties": {
      "OptionalResources": [{
         "ResourceId": "0000000-0000-0000-000-000000000000",
         "Quantity": 1
       }]
    }
}
```
