The time in a 24-hour, sortable format HH:mm:ss.mmmm. 

> Platforms Supported: **All** 

> See also [${processtime}](ProcessTime-Layout-Renderer), [${date}](Date-Layout-Renderer), [${longdate}](Longdate-Layout-Renderer), [${shortdate}](Shortdate-Layout-Renderer)

## Configuration Syntax
```
${time:universalTime=Boolean:invariant=Boolean}
```

## Parameters
### Rendering Options
* **universalTime** - Indicates whether to output UTC time instead of local time. Boolean Default: False
* **invariant** - Indicates whether to output in invariant time format, and not lookup of current cultureinfo. Boolean Default: true (Before NLog 5.0 the default was false)
  > Introduced with NLog 4.5.2
* **culture** - Culture used for time format. Default: _InvariantCulture_
  > Introduced with NLog 5.0