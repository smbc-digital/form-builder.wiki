# File upload pages

## In-form File upload pages

For information about the design patterns used for in-form optional and mandatory file upload refer to [Stockport design patterns](https://github.com/smbc-digital/patterns/wiki/Document-upload)

For implementation of the pattern, refer to the element sections for [File upload](https://github.com/smbc-digital/form-builder/wiki/File-Upload) and [Multiple file upload](https://github.com/smbc-digital/form-builder/wiki/multiple-file-upload)

## Out-of-form file upload pages

For information about the design patterns used for out-of-form file upload refer to [Stockport design patterns](https://github.com/smbc-digital/patterns/wiki/Document-upload)

Because this pattern requires reCaptcha to be present to stop bot spamming, we need to cater for non-javascript users as the reCaptcha will not render for them. In addition to the implementation of [Multiple file upload](https://github.com/smbc-digital/form-builder/wiki/multiple-file-upload), the 1st element in the Elements list should be a [Warning element](https://github.com/smbc-digital/form-builder/wiki/Warning) with the property 'NoScript' set to true. This will display the warning if a user has JavaScript disabled; the warning text will be defined by content on a form by form basis.

Out of form Document upload uses a reserved page slug of `document-upload` and consists on only two pages. These are `document-upload` and a related `success` page with a render condition using the `IsFileUploadNullOrEmpty` condition type

