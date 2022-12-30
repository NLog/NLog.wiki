ASP.NET Response Trailers

> Platforms Supported: **Limited** (Only supported in [Asp.NetCore](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.ihttpresponsetrailersfeature))

> Introduced with NLog.Web.AspNetCore v5.1.0

## Configuration Syntax
```
${aspnet-response-trailers}
```

## Options
- **Items** - Trailer names to be rendered. A list of keys can be passed as comma separated values, e.g.: `Key1,Key2` (Not specified means all)
  > Before NLog.Web / NLog.Web.AspNetCore v5.2.1 then the option was called `TrailerNames`
- **Exclude** - Trailer names to be excluded. . A list of keys can be passed as comma separated values, e.g.: `Key1,Key2`
