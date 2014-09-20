You can create your custom controller response by deriving from `ControllerResponse` base class and implement Process method.

#### Example

```csharp
public class MyControllerResponse : ControllerResponse
{
	public override ControllerResponseResult Process()
	{
		// Do your response action

		return ControllerResponseResult.Default;
	}
}
```

If your controller will return this controller response then `Process` method will be called by framework after controller execution, or on async controllers responses execution if your controller was an async controller.

* Base controller response class have properties like controller do to access AcspNet modules like `DataCollector` or `AcspNetContext`, you can use them to do your actions;

*  Additional module available to controller response is `ResponseWriter`, this module provides writing to response;

*  Process controller should return one of `ControllerResponseResult` enum types:
 - `Default` - default result, framework will process other controllers and generate a page;
 - `RawOutput` - indicates what subsequent controllers execution should be stopped (for example, if you are providing some custom output to client);
 - `Redirect` - indicates what controller response doing some client redirection, technically same as `RawOutput`.

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Custom-AcspNet-bootstrapper) [Next page >>](https://github.com/i4004/AcspNet/wiki/Mocking-controllers-and-views)
