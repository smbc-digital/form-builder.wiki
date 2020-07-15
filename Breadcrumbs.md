## Overview

Breadcrumbs are links for meaningful navigation. Typically a website has a hierarchical navigation structure.
That show the use where they are in the website. However since the forms are not integrated into the CMS they have to be inserted manually.

## Syntax 

The Breadcrumbs are placed in the root node of the json
```json
{
  "FormName": "UI Breadcrumbs",
  "StartPageSlug": "page0",
  "BreadCrumbs": [
    {
      "Text": "Text of Link, typically Home Page",
      "Url": "Home Page Url"
    },
    {
      "Text": "Sub-Section Title",
      "Url": "Sub-Section Url"
    },
        {
      "Text": "Sub-Sub-Section Title",
      "Url": "Sub-Sub-Section-Url"
    },
  ],
  "Pages": [
  ]
}
```

### Example

```json
{
"FormName": "UI Breadcrumbs",
  "StartPageSlug": "page0",
  "BreadCrumbs": [
    {
      "Text": "Home",
      "Url": "https://www.stockport.gov.uk"
    },
    {
      "Text": "Bins and recycling",
      "Url": "https://www.stockport.gov.uk/topic/bins-and-recycling"
    }
  ],
}
```

## Displaying Bread Crumbs

DisplayBreadcrumbs is a property of a page. if DisplayBreadbrumbs is set to **'true'** (json boolean) the breadcrumbs are displayed. If set to **'false'** or not set at all the breadcrumbs are hidden

### examples

Here DisplayBreadbrumbs is set to **true** and displays  breadcrumbs 
```json
 {
      "Title": "Page 0",
      "PageSlug": "page0",
      "HideTitle": true,
      "DisplayBreadcrumbs": true,
      "Elements": [
       /*Element Stuff*/
      ],
      "Behaviours": [
        {
          "conditions": [],
          "behaviourType": "GoToPage",
          "PageSlug": "page1"
        }
      ]
    },
```



Here DisplayBreadcrumbs is not set and hides breadcrumbs.

```json
 {
      "Title": "Textbox example",
      "PageSlug": "page1",     
      "Elements": [
         /*Element Stuff*/
      ],
      "Behaviours": [
        {
          "conditions": [],
          "behaviourType": "GoToPage",
          "PageSlug": "page2"
        }
      ]
    },
```
