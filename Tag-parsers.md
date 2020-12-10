## Related
* [Formatters](https://github.com/smbc-digital/form-builder/wiki/Formatter)


**NOTE:** Currently only works with `Text` property

**NOTE:** The displayed value **MUST** be required and cannot be optional

**NOTE:** Currently will work with string, DateTime [Formatters](https://github.com/smbc-digital/form-builder/wiki/Formatter)
## Tag parsers

Tag parsers allow us to show a collected form data value on a page. This allows us to display the users `firstname` and `lastname` if collected on a previous page or show some other form data which has been collected.


The tag is broken down into two sections, the first part is the Tag type, the seconds is the related id.

 `{{QUESTION:FirstName}}` 

so the example above is using the `QUESTION` tag parser and will be replaced with the answer value from the question with id `FirstName`

# Formatters

You have the ability to specify a formatter for the value which is to be displayed, this can be done by suppplying an additional value when adding a tag parser, refer to the [Formatters](https://github.com/smbc-digital/form-builder/wiki/Formatter) entry 

# Current Tag parsers

|  Tag | Example |
|--------------------------|-------|
|  Question           |    {{QUESTION:FirstName}}  |
|  Form data           |    {{FORMDATA:caseReference}}  |
|  Button          |    {{BUTTON:www.stockport.gov.uk:Go to homepage}}  |


## Question
Question allow you to display any answer to a question which has been asked within the form

```json
{
    "Type": "p",
    "Properties": {
        "Text": "thank you {{QUESTION:firstName}} {{QUESTION:lastname}} for your application"
    }
},
```

## Formdata

FormData allows you to display a collected value which has not come directly from a question within the form, This could have come from `IncomingValues` or `RetrieveExternalData`

```json
{
    "Type": "p",
    "Properties": {
        "Text": "your case reference is: {{FORMDATA:caseReference}}"
    }
},
```


## Button

**NOTE:** the url provided must be in www.stockport.gov.uk, do not include the https:// this is added for you

Button allows you to display a link styled as a button with the correct html properties for target `_blank` and `noreferrer`.

The first part is the url for the link. The second part is the text used


```json
{
    "Type": "p",
	"Properties": {
	"Text": "{{BUTTON:www.stockport.gov.uk:Go to the homepage}}"
    }
}
```

## Question with Formatter

Displayed the question `dateValue` with the full-date formatter

```json
{
    "Type": "p",
    "Properties": {
        "Text": "your case reference is: {{QUESTION:dateValue:full-date}}"
    }
},
```