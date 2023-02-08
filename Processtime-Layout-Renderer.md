The process lifetime in format HH:mm:ss.mmm.

> Platforms Supported: **All**

> See also [${time}](Time-Layout-Renderer), [${date}](Date-Layout-Renderer), [${longdate}](Longdate-Layout-Renderer), [${shortdate}](Shortdate-Layout-Renderer)

## Configuration Syntax
```
${processtime:invariant=Boolean}
```

## Parameters
### Rendering Options
* **invariant** - Indicates whether to output in invariant time format, and not lookup of current cultureinfo. Boolean Default: true (Before NLog 5.0 the default was false)
  > Introduced with NLog 4.5.2
* **culture** - Culture used for time format. Default: _InvariantCulture_
  > Introduced with NLog 5.0