## Related
* [Inbound Values](https://github.com/smbc-digital/form-builder/wiki/InboundValues/)


|  Property | Type  | Required  | Default Value  | Description  |
|--------------------------|-------|-----------|----------------|--------------|
|  QuestionId              |    string   | ✔️  |  ❌ |  Question id for the map element |
|  Optional              |    bool |  ❌  |  false |  Sets if the map is optional |
|  Source                   |     string  | ✔️  |  ❌ | Source url to map js files  |
|  NoMapContent                    |     string  | ✔️  |  ❌ | Content to be shown if user does not have js enabled within their browser   |

## Checkbox examples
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