ASP.NET Trace Identifier 

> Platforms Supported: **All** (Supported in [ASP.NET Core](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.httpcontext.traceidentifier) and [ASP.NET](https://docs.microsoft.com/en-us/dotnet/api/system.web.httpworkerrequest.requesttraceidentifier))

> Introduced in NLog.Web.AspNetCore ver. 4.3.1 and NLog.Web ver. 4.7.1

## Configuration Syntax
```
${aspnet-TraceIdentifier:ignoreActivityId=boolean}
```

## Options: 

* **ignoreActivityId**: ASP.NET Core 3 only: if true - use `HttpContext.TraceIdentifier` instead of `System.Diagnostics.Activity.Current.Id`


## Notes

### Which TraceIdentifier is used?

- ASP.NET Core 3: by default `System.Diagnostics.Activity.Current.Id`. 
- ASP.NET Core 1+2: `HttpContext.TraceIdentifier`
- ASP.NET: `HttpWorkerRequest.RequestTraceIdentifier`.
   - Requires IIS ETW feature enabled, see [Microsoft docs](https://docs.microsoft.com/en-us/iis/configuration/system.webServer/httpTracing/)
   - Alternative could use [${activityid}](https://github.com/NLog/NLog/wiki/Trace-Activity-Id-Layout-Renderer) together with `CorrelationManager.ActivityId`.


See [code](https://github.com/NLog/NLog.Web/blob/master/src/Shared/LayoutRenderers/AspNetTraceIdentifierLayoutRenderer.cs)