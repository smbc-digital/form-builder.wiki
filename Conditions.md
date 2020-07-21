# Conditions


## Overview

A condition is like equal to or greater than in normal programming languages. It compares a value of a form element to a value and returns true if a condition is met. If the condition or conditions defined in the behavior are true. The action defined in the behavior is carried out. The conditions are enumerated as follows

```c#

namespace form_builder.Enum
{
    public enum ECondition
    {
        Undefined = 0,
        EqualTo,
        CheckboxContains,
        IsNullOrEmpty,
        IsBefore,
        IsAfter,
        GreaterThan,
        LessThan,
        GreaterThanEqualTo,
        LessThanEqualTo,
        EndsWith 
    }
}

```

 - String Conditions
    - [Checkbox Contains](https://github.com/smbc-digital/form-builder/wiki/checkbox-contains)
    - [Equal to](https://github.com/smbc-digital/form-builder/wiki/equal-to)
    - [Is Null or Empty](https://github.com/smbc-digital/form-builder/wiki/is-null-or-empty)
    - [Ends with](https://github.com/smbc-digital/form-builder/wiki/ends-with)
  - Date Conditions
    - [Is Before](https://github.com/smbc-digital/form-builder/wiki/is-before)
    - [Is After](https://github.com/smbc-digital/form-builder/wiki/is-after)
  - Integer Conditions
    - [Greater Than](https://github.com/smbc-digital/form-builder/wiki/more-than)
    - [Less Than](https://github.com/smbc-digital/form-builder/wiki/less-than)
    - [Greater Than or Equal To](https://github.com/smbc-digital/form-builder/wiki/greater-than-equal-to)
    - [Less Than or Equal To](https://github.com/smbc-digital/form-builder/wiki/less-than-equal-to)

## Creating a new condition

In this example we will create an example that compares a monetary value.If the monetary value is greater than the value it returns **true**. This comparator will be called CostsMoreThan.

### 1.Enum
Go to the Econdition.csin the Enum folder and add CostsMoreThan in the enum as follows:

```c#
public enum ECondition
    {
        Undefined = 0,
        EqualTo,
        CheckboxContains,
        IsNullOrEmpty,
        IsBefore,
        IsAfter,
        GreaterThan,
        LessThan,
        GreaterThanEqualTo,
        LessThanEqualTo,
        EndsWith,
        CostsMoreThan /*New Value*/
    }
```

### 2. Creating the comparator

A comparator(my neologism)

In the conditions folder create a new class CurrencyComparotor and add the following 

```c#
using System;
using System.Collections.Generic;
using form_builder.Models;

namespace form_builder.Conditions
{
    public static class CurrencyComparator
    {

        public static bool CostsMoreThan (Condition condition, Dictionary<string, dynamic> viewModel)
        {
            if (viewModel.ContainsKey(condition.QuestionId) &&
                 decimal.Parse(viewModel[condition.QuestionId]) > GetDecimalValue(condition.ComparisonValue))
                return true;
            return false;
        }


        public static decimal GetDecimalValue(string comparisonValue)
        {
            var success = decimal.TryParse(comparisonValue, out decimal decValue);
            if (success)
                return decValue;
            return 0.00M;
        }
    }
}

```

3. Adding it to ConditionValidator

In ConditionValidatorClass there is a dictionary object that maps ECondition to Comparator functions 

So add the new Enumerator value and the new CurrencyComparotFunction, CostMoreThan, to the the ConditionList dictionaryas shown below:

```c#
using System;
using System.Collections.Generic;
using form_builder.Enum;
using form_builder.Models;

namespace form_builder.Conditions
{
    public class ConditionValidator
    {
        private Dictionary<ECondition, Func<Condition, Dictionary<string, dynamic>, bool>> ConditionList =

        new Dictionary<ECondition, Func<Condition, Dictionary<string, dynamic>, bool>>()
        {
            { ECondition.IsBefore, DateComparator.DateIsBefore },
            { ECondition.IsAfter, DateComparator.DateIsAfter },
            { ECondition.IsNullOrEmpty, StringComparator.IsNullOrEmpty },
            { ECondition.EqualTo, StringComparator.IsEqualTo },
            { ECondition.CheckboxContains, StringComparator.CheckboxContains },
            { ECondition.GreaterThan, IntegerComparator.IsGreaterThan },
            { ECondition.LessThan, IntegerComparator.IsLessThan },
            { ECondition.GreaterThanEqualTo, IntegerComparator.IsGreaterThanEqualTo },
            { ECondition.LessThanEqualTo, IntegerComparator.IsLessThanEqualTo },
            { ECondition.EndsWith, StringComparator.EndsWith },

            //New Dictionary Item
            { ECondition.CostsMoreThan, CurrencyComparator.CostsMoreThan}
        };

        public bool IsValid(Condition condition, Dictionary<string, dynamic> viewModel)
        {
            return ConditionList[condition.ConditionType](condition, viewModel);
        }

    }
}
```

### 4. Adding it to a form

If you want to add a condition where if something goes a specific page depending on whether something costs more than £50 pounds. Create the following behaviour

```json
{
    "behaviourType": "GoToPage",
    "page-slug": "more-than-fifty"
     "conditions":[
      {
            "conditionType": "CostsMoreThan",
            "comparisonValue": 50.00,
            "questionId": "cost"
      }
   ]
}
```