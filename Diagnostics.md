You can process exceptions catched by framework or trace all requests.

## Processing exceptions

```csharp
	public class Startup
	{
		public void Configuration(IAppBuilder app)
		{
			app.UseAcspNet();
			AcspNetOwinMiddleware.OnException += Ex;
		}

		private static void Ex(Exception e)
		{
			// Processing exception
		}
	}
```

## Tracing requests

### Manual

You can manually process all request data

```csharp
	public class Startup
	{
		public void Configuration(IAppBuilder app)
		{
			app.UseAcspNet();
			AcspNetOwinMiddleware.OnException += Ex;
		}

			AcspNetOwinMiddleware.OnTrace += OnTraceRequest;
		}

		void OnTraceRequest(IOwinContext context)
		{
			// As example writing some request information to trace
			Trace.WriteLine(string.Format("[{0}] [{1}] {2}", DateTime.Now.ToString("dd.MM.yyyy HH:mm:ss:fff", CultureInfo.InvariantCulture), context.Request.Method, context.Request.Uri.AbsoluteUri));
		}
	}
```

### Auto

Or just set framework via [configuration](https://github.com/i4004/AcspNet/wiki/AcspNet-configuration) to do automatic tracing: it will send request information (request time, method type, full request URl) in VS output window and console on each request.

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Lists-generator) [Next page >>](https://github.com/i4004/AcspNet/wiki/Dependency-injection)
