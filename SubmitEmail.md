# Submit and Email

## Overview
SubmitAndEmail submits a form where the only required action is to send an email

The syntax is:

- BehaviourType: "SubmitAndEmail"
- conditions: List<conditions>

## Example

The below behaviour submits a form to 
```json
 "Behaviours": [
        {
          "conditions": [],
          "behaviourType": "SubmitAndEmail",
          "pageSlug": "success"
        }
      ]
```

## Setting up the email address

The email to and subject is set up in the emailconfigutation.[environment].json in the email-config folder in the dsl folder.

```json
[
  {
    "formName": [ "form-name-1", "form-name-2" ],
    "recipient": [ "emailaddress1@domain", "emailaddress2@domain"],
    "subject": "Subject"
  }
]
```