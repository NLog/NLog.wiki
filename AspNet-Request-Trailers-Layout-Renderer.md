ASP.NET Request Trailers

> Platforms Supported: **Limited** (Only supported in [Asp.NetCore](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.ihttprequesttrailersfeature))

> Introduced with NLog.Web.AspNetCore v5.1.0

## Configuration Syntax
```
${aspnet-request-trailers}
```

## Options
- **TrailerNames** - Trailer names to be rendered (Not specified means all)
- **Exclude** - Trailer names to be excluded.
