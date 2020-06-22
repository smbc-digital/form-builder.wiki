## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  FeedbackPhase              |    string   | ✔️  |  ❌ | Phase to be shown in the feedback section, this is ALPHA or BETA |
|  FeedbackForm              |    string   | ✔️  |  ❌ | link to the feedback form |


![image](https://user-images.githubusercontent.com/35955528/85293546-6b353f80-b495-11ea-9731-7fe51cecaada.png)

### FormJson Example:
```json
{
  "FormName": "Test form",
  "BaseURL": "test-form",
  "StartPageSlug": "page-one",
  "FeedbackPhase": "alpha",
  "FeedbackForm": "https://stockport.gov.uk/",
  "Pages": [],
}
```
