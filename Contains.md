The contains condition checks whether an answer to a question contains a specified value.

This can be useful for checkbox but also other inputs where a contains is required.

The condition syntax is:

### New Syntax
```json
{
    "conditionType": "Contains",
    "comparisonValue": "pears",
    "questionID" : "favorouriteFruits"
}
```

for "banana,apples,pears" this gives true
for "banana,apples" this gives false

### Legacy Syntax
```json
{
    "checkboxContains": "checkBoxContains",
    "questionID" : "favorouriteFruits"
}
```

