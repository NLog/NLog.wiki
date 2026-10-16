ASP.NET AppBasePath (Content Root)

> Platforms Supported: **All** (Supported in [Asp.NET](https://docs.microsoft.com/dotnet/api/system.web.httpserverutility.mappath) and [Asp.NetCore](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostenvironment.contentrootpath))

> Introduced with NLog.Web.AspNetCore v4.5.0 and NLog.Web v4.5.2

> See also [${processdir}](https://github.com/NLog/NLog/wiki/ProcessDir-Layout-Renderer) , [${basedir}](https://github.com/NLog/NLog/wiki/Basedir-Layout-Renderer) , [${currentdir}](https://github.com/NLog/NLog/wiki/CurrentDir-Layout-Renderer) , [${tempdir}](https://github.com/NLog/NLog/wiki/TempDir-Layout-Renderer), [${aspnet-webrootpath}](AspNet-WebRootPath-layout-renderer)

## Configuration Syntax
```
${aspnet-appbasepath}
```

## Remarks
Application base path is also known as the content root, while [wwwroot](https://github.com/NLog/NLog/wiki/AspNet-WebRootPath-layout-renderer)-path is root directory for static content.