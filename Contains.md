The contains condition checks whether an answer to a question contains a specified value.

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

