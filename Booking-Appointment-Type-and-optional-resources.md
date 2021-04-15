## Appointment Type

This object contains the AppointmentId any Optional resources and the Env it is associated with.

## Appointment Type object

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Environment |   string |  ✔️ |  ❌ |  Environment |
|  AppointmentId |   string  |  ✔️ |  ❌ |  UniqueId for Appointment type |
|  OptionalResources | Array[OptionalResources] |  ❌ |  ❌ |  Optional list of resources for appointment |

###  AppointmentTypes example
```json
{
    "Type": "Booking",
    "Properties": {
        "AppointmentTypes": [
            {
                "Environment": "int",
                "AppointmentId": "000000000000-0000-0000-0000-000000000000"
            },
            {
                "Environment": "qa",
                "AppointmentId": "000000000000-0000-0000-0000-000000000000"
            }
        ]
    }
}
```

---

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
        "AppointmentTypes": [
            {
                "Environment": "int",
                "AppointmentId": "000000000000-0000-0000-0000-000000000000",
                "OptionalResources": [
                    {
                        "ResourceId": "0000000-0000-0000-000-000000000000",
                        "Quantity": 1
                    }
                ]
            }
        ]
    }
}

```

---

## Booking Id Sourced from the previous answer

The AppointmentTypes array will need to include 'AppointmentIdKey' field to match the question id to retrieve the element appointment id value.

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  AppointmentIdKey|   string |  ❌ |  ❌ | Id to match to Question Id |


```json
{
    "Type": "Booking",
    "Properties": {
        "AppointmentTypes": [
            {
                "Environment": "int",
                "AppointmentIdKey": "{questionid}"
            }
        ]
    }
}