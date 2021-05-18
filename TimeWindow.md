The TimeWindow feature gives the developer the ability to release a form at a specific date and time or remove a form at a specific date and time.

*NOTE - You can supply 'Start' and 'End' values or just one of the two values.
When 'Start' is provided, the form will be available after that date.
When 'End' date is provided, the form will be available before that date .
When both values are provided, the form will be available only between the Start and End date.

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Type|    enum     | ✔️  |  ❌ | [Current List of EnabledFor types](https://github.com/smbc-digital/form-builder/wiki/EnabledFor-Types) |
|  Start|    DateTime | ✔️❌  |  0001-01-01T12:00:00 |  Date and time to release the form. |
|  End|    DateTime | ✔️❌  |  9999-12-31T11:59:59 |  Date and time to disable the form  |


## Example
```json
 "EnvironmentAvailabilities": [
    {
      "Environment": "local",
      "IsAvailable": true,
      "EnabledFor": [
        {
          "Type": "TimeWindow",
          "Properties": {
            "Start": "2021-05-18T01:00:00",
            "End": "2022-05-18T01:00:00"
          }
        }
      ]
    }
  ]
```