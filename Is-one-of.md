The Is one of condition checks whether an answer to a question is one of a list of specified values.

This can be useful for radio buttons but could also be applied to other question types.

### Syntax
```json
{
    "conditionType": "IsOneOf",
    "comparisonValue": "pears,apples,grapes",
    "questionID" : "favorouriteFruits"
}
```

If the answer is "pears" or "apples" or "grapes" this gives true
If the answer is anything else this gives false