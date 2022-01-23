ASP.NET Request URL

> Platforms Supported: **All**

> Introduced in NLog.Web 4.3

## Configuration Syntax
```
${aspnet-request-url:IncludeHost=boolean:IncludePort=boolean:IncludeQueryString=boolean:IncludeScheme=boolean}
```

## Parameters
* **IncludeHost** - Include the host name? Default is `true`.
* **IncludePort** - Include the port number? Default is `false`.
* **IncludeQueryString** - include the querystring. Default is `false`.
* **IncludeScheme** - Includes the sheme? (Ex. `http://` or `https://`). Default is `true`.
  > Introduced in NLog.Web.AspNetCore v4.4.1 and NLog.Web v4.5.1.
* **IncludePath** - Include the path?. Default is `true`.
  > Introduced in NLog.Web.AspNetCore v5.0 and NLog.Web v5.0.
* **UseRawTarget** - Extract the path from IHttpRequestFeature.RawTarget? Default is `false`.
  > Introduced in NLog.Web.AspNetCore v4.9.2 (Not supported for NLog.Web)

## Examples

```
${aspnet-request-url:IncludeQueryString=true} - produces http://www.exmaple.com/?t=1
${aspnet-request-url:IncludeQueryString=false} - produces http://www.exmaple.com/
${aspnet-request-url:IncludePort=true} - produces http://www.exmaple.com:80/
${aspnet-request-url:IncludePort=false} - produces http://www.exmaple.com/
${aspnet-request-url:IncludePort=true:IncludeQueryString=true} - produces http://www.exmaple.com:80/?t=1
${aspnet-request-url:IncludeScheme=false} - produces www.exmaple.com 
```