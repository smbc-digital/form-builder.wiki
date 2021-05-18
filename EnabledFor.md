# EnabledFor

...

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  Type|    enum     | ✔️  |  ❌ |  EnabledFor type |
|  Start|    DateTime | ✔️  |  ❌ |  Date and time to release the form. |
|  End|    DateTime | ✔️  |  ❌ |  Date and time to disable the form  |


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