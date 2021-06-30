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
              `"Type": "flowtoken",`
              `"AuthToken": "TestToken"`
`}`

The main difference is the addition of the "Type": "flowtoken" 
The URL is set to the url provided in the **When a HTTP request is received** part of the flow. 
There will be a dev and live flow. This will be reflected in the json. LOCAL INT and QA go to the Dev url and Stage and Prod had the live url.

## Power Automate Setup
The flow will receive json object from the form builder. In the headers will the be authtoken. Within the first step it needs to know the format of the json. There is a bash script to help create that json. This is written in the first step.

Power Automate/flow are found here. **https://emea.flow.microsoft.com/en-us/**

Click on **My Flows** to see the flows. **Share with me** is ones others have created or you've shared.

## Common PowerAutomate actions and connectors
* Adding to a Sharepoint data list (Microsoft lists). Spreadsheets in the cloud. 
* Creating or uploading a file to a sharepoint folder(s). HTML files with easy reading coloured rows.
* Sending email internal and external (based on form data)
* Creating teams notifications
* Checking security based on auth token.
* Decision trees based on an answer.
