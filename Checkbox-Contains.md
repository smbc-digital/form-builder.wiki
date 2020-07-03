The Checkbox contains condition checks whether an answer to a checkbox question with multiple values contains a value.
Html returns an array but formb-uilder converts this to a string by contatanating the values eg ["banana","apples","pears"] gives
"banana,apples,pears"

The condition syntax is:

### New Syntax
```json
{
    "conditionType": "checkBoxContains",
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

