# Behaviours

- [GoToPage](https://github.com/smbc-digital/form-builder/wiki/go-to-page)
- [GoToExternalPage](https://github.com/smbc-digital/form-builder/wiki/external-page)
- [SubmitAndPay](https://github.com/smbc-digital/form-builder/wiki/submit-and-pay)
- [SubmitForm](https://github.com/smbc-digital/form-builder/wiki/submit-form)

# Overview 

A behaviour is a page which tells the form to do after the form data is submitted. In the page section of a form there is a page 

# Structure

behaviours : List<Behaviour>

A behaviour i structure in the following way

 BehaviourType: Enumarator
 Conditions: List<Condition>
 BehaviourRealted info such as webservice url and gottoPage


BehaviourType is an enumaroto. The values are given below:

```c#
namespace form_builder.Enum
{
    public enum EBehaviourType
    {
        Unknown,
        GoToPage,
        SubmitForm,
        GoToExternalPage,
        SubmitAndPay
    }
}
```

If all the conditions are True the behaviour is acted upon. If the conditions are not true. It goes to the next behaviour. There should be a default behaviour with no conditions whith not conditions at the end of the list which is called when non of the conditions of the previous beahviour are true.