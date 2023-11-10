# Submit without submission

## Overview
SubmitWithoutSubmission submits a form where there is no external processing to be done eg. no Verint Case, no Payment to be handled, or no Uniform Case. It it also suitable for forms with Bookings without payment as Formbuilder can handle Confirming the appointment.

The syntax is:

- BehaviourType: "SubmitWithoutSubmission"
- conditions: List<conditions>

**NOTE - You must use GenerateReferenceNumber and the associated properties in the Schema, refer to the [Generating Reference Numbers page](https://github.com/smbc-digital/form-builder/wiki/add-reference-numbers) for details.**

## Example

The below behaviour submits a form using SubmitWithoutSubmission 
```json
 "Behaviours": [
        {
          "conditions": [],
          "behaviourType": "SubmitWithoutSubmission",
          "pageSlug": "success"
        }
      ]
```