Views is a classes specifically designed to generated HTML content.

Each user created view must be derived from `View` class.

Views have limited amount of AcspNet modules, only modules useful for HTML content generation (to keep code [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design));

#### Example

```csharp
public class LoggedUserPanelView : View
{
	public ITemplate Get(string userName)
	{
		var tpl = await TemplateFactory.Load("Shared/LoginPanel/LoggedUserPanel");

		tpl.Add("UserName", userName);

		return tpl;
	}
}
```

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Controllers-model-binding) [Next page >>](https://github.com/i4004/AcspNet/wiki/Views-properties)
