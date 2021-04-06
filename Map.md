Refer to [Stockport Design System](https://github.com/smbc-digital/stockportgov-design-system/wiki/Map) for styling information and reference images

## Related
* [Inbound Values](https://github.com/smbc-digital/form-builder/wiki/InboundValues/)

## DSL properties

|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Unique question id allowed charatcers are [a-zA-Z] only  |
|  Optional              |    bool |  ❌  |  false |  Sets if the map is optional |
|  Source                   |     string  | ✔️  |  ❌ | Source url to map js files  |
|  NoMapContent                    |     string  | ✔️  |  ❌ | Content to be shown if user does not have js enabled within their browser   |
|  SummaryLabel |     string |  ❌  | ❌ | Change the label associated with this input on the summary |

## Map examples

### DS Json for maps:
```json
 {
   "Type": "Map",
   "Properties": {
     "QuestionId": "map",
      "NoMapContent": "JS disabled, please call.....",
      "Source": "https://url.com/webmapping/int/generic-map"
      }
}
```