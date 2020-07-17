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
