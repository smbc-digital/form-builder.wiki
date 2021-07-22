## Preview mode

Preview mode allows you to view and validate a form without the need of uploading it to your configured form schema storage provider. It works by when navigating to `/preview` and uploading a txt/json file, It will take that file and validate it, show you any errors if applicable and if valid will redirect you to the temporarily created form from the provided file. This temporary form is avaibale for 30 minutes.

You may remove the form early by clicking the link within the banner along to top showing that you are in preview.

PreviewMode is configured via Config value `PreviewModeEnabled`

# Preview page
![image](https://user-images.githubusercontent.com/35955528/126630929-fc2ace52-b818-437f-a402-9c1a19d94cf9.png)

# Form in preview mode (note the banner)
![image](https://user-images.githubusercontent.com/35955528/126630969-6ce0c154-9e4f-4489-bde7-8a784a71d9f2.png)

# Form error summary 
![image](https://user-images.githubusercontent.com/35955528/126631057-95bc6498-6717-47f0-a957-fa38451d4d38.png)