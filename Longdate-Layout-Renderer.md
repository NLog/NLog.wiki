The date and time in a long, sortable format `yyyy-MM-dd HH:mm:ss.ffff`. 

> Platforms Supported: **All** 

> Alternative [${date:format=yyyy-MM-dd_HH}](Date-Layout-Renderer) can be used to customize the DateTime-format.

## Configuration Syntax
```xml
${longdate:universalTime=Boolean}
```

## Parameters
### Rendering Options
* **universalTime** - Indicates whether to output UTC time instead of local time.Boolean Default: False

## Time Source Precision
NLog uses local-time by default, but because conversion from machine-time to local-time has an overhead, then NLog uses cached time-source `FastLocal` with 15ms time-precision that follows [Environment.TickCount](https://learn.microsoft.com/dotnet/api/system.environment.tickcount). For high time-precision and still fast performance, then it is recommended to use [[Time-source]] `AccurateUtc` (Time-precision of 1ms)