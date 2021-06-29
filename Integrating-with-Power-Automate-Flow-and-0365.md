Instead of connecting a restful service in the backoffice, FormBuilder is able to post data directly to PowerAutomate "HTTP Request" end points.
(Using the step "**When a HTTP request is received**")
There is a Template of the flow with the main steps called **Base flow template**. 

## Use Case
TBC - Need to provide an overview of appropriate use cases for O365/Sharepoint over other corporate capabilities.

## Form Builder Setup
The form builder json needs a specific submit slug as shown here.

`{`
              `"Environment": "Int",`
              `"URL": "https://prod-244.westeurope.logic.azure.com:443/workflows/45cc0c6dd30d4ebda679d81f55a1c850/triggers/manual/paths/invoke?api-version=2016-06-01&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=io_gVeLWk4Q6rbp3hkqcWPyPEm4p8sIa15PiGH3vY7o",`
              `**"Type": "flowtoken"**,`
              `"AuthToken": "TestToken"`
`}`



## Power Automate Setup

The basic set up for a PowerAutomate flow to receive a http request is as follows...

## Common PowerAutomate actions and connectors
* Adding to a Sharepoint data list
* Creating or uploading a file
* Sending email
* Creating teams notifications