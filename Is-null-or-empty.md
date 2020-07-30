Is Null or Empty checks if a value is null or empy e.g foo = "" and true returns true while foo="pears" and false returns fals 
The condition syntax is:

### New Syntax
```json
{
    "conditionType": "IsNullOrEmpty",
    "comparisonValue": true,
    "questionID" : "favorouriteFruit"
}
```

for "" this gives true
for "apples" this gives false

### New Syntax
```json
{
    "conditionType": "IsNullOrEmpty",
    "comparisonValue": false,
    "questionID" : "favorouriteFruit"
}
```
for "" this gives false
for "apples" this gives true

### Legacy Syntax
```json
{
    "isNullOrEmpty": true,
    "questionID" : "favorouriteFruits"
}
```

```json
{
    "isNullOrEmpty": false,
    "questionID" : "favorouriteFruits"
}
```

Legacy syntax is the one working currently