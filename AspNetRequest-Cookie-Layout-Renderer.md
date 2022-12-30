ASP.NET Request Cookie key/value pairs. 

> Platforms Supported: **All**

> Introduced in NLog.Web 4.3

## Configuration Syntax
```
${aspnet-request-cookie:cookieNames=String[]:outputFormat=Enum
    :itemSeparator=String:valueSeparator=String
    :valuesOnly=Boolean}
```

## Parameters
### Rendering Options
* **items** - Cookie key name(s). A list of keys can be passed as comma separated values, e.g.: `Key1,Key2`.
  > Before NLog.Web + NLog.Web.AspNetCore ver. 5.2.1 then the option was called `cookieNames`.

  > With NLog.Web + NLog.Web.AspNetCore ver. 4.9 then all cookies will be rendered, when not specified.
* **exclude** - Cookie key names to exclude, when not having specified _cookieNames_. A list of keys can be passed as comma separated values, e.g.: `Key1,Key2`
  > Introduced with NLog.Web + NLog.Web.AspNetCore ver. 4.9

### Formatting options
* **outputFormat** - Renders as flat string or as JSON. Default: `Flat`.
  - `Flat` - Key-value-pair as standard string
  - `JsonArray` - Key-value-pair in JSON-array (Introduced with NLog 5.0, replaces now obsolete `Json`)
  - `JsonDictionary` - Key-value-pair as JSON-dictionary. (Introduced with NLog 5.0, replaces now obsolete `singleAsArray`)
  
* **itemSeparator** - Separator between items. Default: `,`. Only applies when OutputFormat is `Flat`.
  > Introduced in NLog.Web.AspNetCore 4.4  / NLog.Web 4.5 
* **valueSeparator** - Separator between value and key. Default: `=`. Only applies when OutputFormat is `Flat`.
  > Introduced in NLog.Web.AspNetCore 4.4  / NLog.Web 4.5 
* **ValuesOnly** Only render the values of the key/value pairs. Default: `false`.
  > Introduced in NLog.Web / NLog.Web.AspNetCore 4.6
* **LowerCaseKeys** - Convert Keys to lowercase. Default: `false`.
  > Introduced in NLog.Web / NLog.Web.AspNetCore 5.1.1

## Remarks
Use this layout renderer to log the value of the specified cookie(s) stored in the ASP.NET Request Cookies collection.

## Examples

In C# code:
```c#
Request.Cookies["key1"] = "value1";
Request.Cookies["id"] = "d4b20a34-6231-4201-83a6-c72599e41164";
```

### Log single cookie in default Flat output format
```
${aspnet-request-cookie:CookieNames=key1}
```
Will print:
```
"key1=value1"
```

### Log multiple cookies in default Flat output format
```
${aspnet-request-cookie:CookieNames=key1,id}
```
Will print:
```
"key1=value1,id=d4b20a34-6231-4201-83a6-c72599e41164"
```

### Log single cookie in JSON output format
```
${aspnet-request-cookie:CookieNames=key1:OutputFormat=JSON}
```
Will print:
```json
[{"key1":"value1"}]
```

### Log multiple cookies in JSON output format
```
${aspnet-request-cookie:CookieNames=key1,id:OutputFormat=JSON}
```
Will print:
```json
[{"key1":"value1","id":"d4b20a34-6231-4201-83a6-c72599e41164"}]
```

### Log single cookie as JSON dictionary output format
```
${aspnet-request-cookie:CookieNames=key1:OutputFormat=JsonDictionary}
```
Will print:
```json
{"key1":"value1"}
```

### Log single cookie in Flat output format as value only
```
${aspnet-request-cookie:CookieNames=key1:ValuesOnly=true}
```
Will print:
```
"value1"
```

### Log single cookie in JSON output format as value only
```
${aspnet-request-cookie:CookieNames=key1:OutputFormat=JSON:ValuesOnly=true}
```
Will print:
```json
["value1"]
```

### Log multiple cookies in JSON output format as value only
```
${aspnet-request-cookie:CookieNames=key1,id:OutputFormat=JSON:ValuesOnly=true}
```
Will print:
```json
["value1","d4b20a34-6231-4201-83a6-c72599e41164"]
```
