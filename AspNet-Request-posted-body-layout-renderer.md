Render the posted body, e.g. FORM or Ajax POST 

> Platforms Supported: **All**

> Introduced in NLog Web.AspNetCore 4.8.1 & NLog.Web 4.8.1

## Configuration Syntax
```
${aspnet-request-posted-body} - Produces - {username:xyz,password:xyz}
```

## Remarks

- Will re-read the input stream and will restore the position before reading (if allowed)