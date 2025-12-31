HostEnvironment Content Root

> Platforms Supported: **All** (Supported in [Asp.NetCore](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostenvironment.contentrootpath) and [Asp.NET](https://docs.microsoft.com/dotnet/api/system.web.httpserverutility.mappath) )

> Introduced with NLog.Extensions.Hosting v6.0.0 and NLog.Web.AspNetCore v6.0.0 and NLog.Web v6.0.0

## Configuration Syntax
```
${host-rootdir}
```

## Remarks
Application base path is also known as the content root, while [wwwroot](https://github.com/NLog/NLog/wiki/AspNet-WebRootPath-layout-renderer)-path is root directory for static content.