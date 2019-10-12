Render the posted body, e.g. FORM or Ajax POST 

> Platforms Supported: **All**

> Introduced in NLog Web.AspNetCore 4.8.1 & NLog.Web 4.8.1

## Configuration Syntax
```
${aspnet-request-posted-body}
```

Render example: `{username:xyz,password:xyz}`

## Parameters:

- **MaxContentLength** - Max size in bytes of the body. Skip logging of the body when larger.
Default 30720 Bytes = 30 KiB 
(0 = No limit, -1 = No Buffer Limit). Introduced in NLog.Web  4.8.2 + NLog.Web.AspNetCore 4.8.2

## Remarks

- Will re-read the input stream and will restore the position before reading (if allowed)