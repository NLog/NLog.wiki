ASP.NET Request capable of upgrading connection to an opaque, bidirectional stream.

- `1` = Capable / Upgradable
- `0` = Not available

> Platforms Supported: **Limited** (Only supported in [Asp.NetCore](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.ihttpupgradefeature.isupgradablerequest))

> Introduced with NLog.Web.AspNetCore v5.1.0

## Configuration Syntax
```
${aspnet-request-bidirectional-stream}
```