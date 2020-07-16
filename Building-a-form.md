# Building a form

This will take you over the basic process of building a form within formbuilder, this will not include more advanced options like Actions/Inbound Values or Payment Calculations.

# Base Form
```
{
    "FormName": "Test form",
    "BaseURL": "test-form",
    "StartPageUrl": "https://www.stockport.gov.uk/start/iag",
    "FirstPageSlug": "page-one"
}
```

This is the start of your form, You are required to have a `FormName`, `BaseURL`, `StartPageUrl` and `FirstPageSlug`. 

`ForName` and `FirstPageSlug` is used within the header section [Header info](https://github.com/smbc-digital/form-builder/wiki/Header)


`BaseURL` refers to the base url within the url example, which users will use to access the form.
The `FirstPageSlug` indicates the entry point to the form
```
https://forms.stockport.gov.uk/BaseURL/FirstPageSlug
```

A user can navigate to the form via forms.stockport.gov.uk/BaseURL/ without the `FirstPageSlug` and with the `FirstPageSlug`. Both are valid.
```
https://forms.stockport.gov.uk/BaseURL/
https://forms.stockport.gov.uk/BaseURL/FirstPageSlug
```

# Availability
Add basic availability to the form, by default forms are enabled, when developing forms it is recommended to disable the form within stage and production.

[How to add Availability](https://github.com/smbc-digital/form-builder/wiki/Availability)

# Breadcrumbs

# Pages

# Success page