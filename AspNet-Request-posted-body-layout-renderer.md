Introduced in NLog Web.AspNetCore 4.8.1 & NLog.Web 4.8.1

Render the posted body, e.g. FORM or Ajax POST 

Supported in ASP.NET &  ASP.NET Core.

## Configuration Syntax
```
${aspnet-request-posted-body} - Produces - {username:xyz,password:xyz}
```

## Remarks

- Will re-read the input stream and will restore the position before reading (if allowed)