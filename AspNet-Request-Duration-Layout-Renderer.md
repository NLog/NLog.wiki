ASP.NET Request Duration. 

> Platforms Supported: **All**

> Introduced with NLog.Web.AspNetCore v5.0.0 and NLog.Web v5.0.0

## Configuration Syntax
```
${aspnet-request-duration}
```

## Options

- **format** - TimeSpan format. Can be any argument accepted by `TimeSpan.ToString(format)`. `string`. Default `null` (Outputs milliseconds)
- **Culture** - The culture used for rendering. Default `CultureInfo.InvariantCulture`
