Integrity checks are small units of code related to features or components that can be defined in the JSON DSL.

When a form is loaded, before it's cached (if caching is turned on), the integrity of the form is checked to ensure it's in a valid state. This happens in `FormSchemaFactory`

If a new component or element is being added to the DSL that contains rules custom logic an integrity check should be created to check these rules.

## Creating an Integrity Check

To create a new Integrity check you must implement the `IFormSchemaIntegrityCheck.Validate` methods. 

```    
    public interface IFormSchemaIntegrityCheck
    {
        IntegrityCheckResult Validate(FormSchema schema);
        Task<IntegrityCheckResult> ValidateAsync(FormSchema schema);
    }
```

the `Validate` methods return an `IntegrityCheckResult` object, this contains an bool `IsValid` flag and a list `Messages` of reasons for failure. 

## Registering a new Integrity Check

Registering an integrity check using dependency injects as below.

`services.AddSingleton<IFormSchemaIntegrityCheck, MyCustomIntegrityCheck>();`

This can be done either directly in `startup.cs` or preferrably in the convenience method `AddSchemaIntegrityValidation` in `ServiceCollectionsExtensions.cs`

