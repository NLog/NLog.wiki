ASP.NET Response Status Code.

> Platforms Supported: **All**

> Introduced in NLog.Web 4.9

## Configuration Syntax
```
${aspnet-response-statuscode:format=d}
```

## Parameters
- **Format** - [Enumeration Format string](https://learn.microsoft.com/en-us/dotnet/standard/base-types/enumeration-format-strings) specifier. Ex. `G` for string-value and `D` for integer-value. Default: `D`
  > Introduced with NLog.Web 5.2.2