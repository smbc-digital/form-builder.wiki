# Provides Formatting to [Tag Parsers](https://github.com/smbc-digital/form-builder/wiki/Tag-parsers)


**NOTE : Three currently available. Two for formatting a DateTime, "full-date", and "time-only" and one for formatting a Button** 


## "full-date"

This is the same as writing dateTimeObject.ToString("dddd d MMMM yyyy")

eg. {{QUESTION:variable-key:full-date}}
Output => "Thursday 1 December 2020"


## "time-only"

This is the same as writing dateTimeObject.ToString("h:mmtt") or dateTimeObject.ToString("htt"), depending on if there are minutes to display or not.
This will display in lowercase.


eg. {{QUESTION:variable-key:time-only}}
Outout => "7am", "12pm", "12:30pm", "5:45pm"


## BUTTON:link

eg: "Text": "BUTTON:go-to-the-homepage"

This will Parse a standard button with a link



## Adding Formatters for TagParser

in form-builder/src/TagParsers/Formatters/ add a class

````
    public class YourFormatter : IFormatter
    {
        public string FormatterName { get => "your-string-identifier"; }

        public string Parse(string value)
        {
            return value.WithSomeFormatting()
        }
    }
````

