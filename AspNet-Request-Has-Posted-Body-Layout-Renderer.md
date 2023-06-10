ASP.NET Http Request includes posted-body Posted Body

- `1` = [CanHaveBody](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.ihttprequestbodydetectionfeature) or ContentLength > 0
- `0` = Not available

> Platforms Supported: > Platforms Supported: **Limited** (Only supported in [ASP.NET Core v5+](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.ihttprequestbodydetectionfeature))

> Introduced with NLog.Web.AspNetCore v5.1.1

## Configuration Syntax
```
${aspnet-request-has-posted-body}
```