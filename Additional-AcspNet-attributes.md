AcspNet have special attributes:

* `[IgnoreControllers(...)]` - attribute which indicates what specified controller should be completely ignored by framework;
* `[IgnoreTypesRegistration(...)]` - attribute which indicates what specified controllers or views types should be excluded from IOC container registration.

### Examples

```csharp
	[IgnoreControllers(typeof(MyController1), typeof(MyController2))]
	public class Startup
	{
		...
```

```csharp
	[IgnoreTypesRegistration(typeof(MyController1), typeof(MyView1))]
	public class Startup
	{
		...
```

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Custom-view-model-validators)