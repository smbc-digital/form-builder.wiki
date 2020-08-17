## Related

This is a full page object, Page objects are used to define what to render to the user on a given page.

```json
    {
      "Title": "Page Title",
      "PageSlug": "page-slug",
      "HideTitle": true,
      "HideBackButton": true,
      "DisplayBreadcrumbs": true,
      "RenderConditions": [],
      "Elements": [],
      "IncomingValues": [],
      "PageActions": [],
      "Behaviours": []
    }
```

To begin add the `PageSlug` and `Title` and `HideBackButton`

`PageSlug` is the page url (do not use `spaces` use `-`, the page slug should be describe the page)

`Title` is the page title and appears in the tab of the browser

`HideBackButton` by default the back button is display, but you can hide the button by passing `true` to this property. This is useful on the `First page` of the form or the `Sucess` page

```json
    {
      "Title": "Page Title",
      "PageSlug": "page-slug",
      "HideTitle": true,
    }
```

`DisplayBreadcrumbs` detemins wether to render the breadrcumsb, By default this is disabled and is normally enabled on `Success` pages and `Endpoint` pages



# Elements

Add elements required for your page

[Elements](https://github.com/smbc-digital/form-builder/wiki/Elements)


# Behaviours

How to add behaviours to your page

[Behaviours](https://github.com/smbc-digital/form-builder/wiki/Behaviours)
