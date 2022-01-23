ASP.NET Request DNS name of the remote client

> Platforms Supported: **All** ([ASP.NET Core](https://docs.microsoft.com/dotnet/api/microsoft.aspnetcore.http.httprequest.host) + [ASP.NET](https://docs.microsoft.com/en-us/dotnet/api/system.web.httprequest.userhostname?view=netframework-4.7.2))

> Introduced in NLog.Web 4.3

## Configuration Syntax
```
${aspnet-request-host}
```

## Remarks
- ASP.NET Core returns the `Host`-Header
- ASP.NET returns the `REMOTE_ADDR`-ServerVariable

See also [[AspNet Request IP Layout Renderer]]