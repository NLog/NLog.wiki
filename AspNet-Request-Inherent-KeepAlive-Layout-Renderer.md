ASP.NET Request using connection transport capable of "inherent keep-alive"

- `1` - Transport will automatically inform the client that connection is still present.
- `0` = inherent keep-alive not available.

> Platforms Supported: **All**

> Introduced with NLog.Web.AspNetCore v5.1.0

## Configuration Syntax
```
${aspnet-request-inherent-keep-alive}
```