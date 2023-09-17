Renders name of the Logger that produced the LogEvent. The Logger name is assigned on Logger creation using `NLog.LogManager.GetLogger("myLoggerName")` or `NLog.LogManger.GetCurrentClassLogger()` (capture class-type-name as Logger-name)

> Platforms Supported: **All**

## Configuration Syntax
```
${logger:shortName=Boolean}
```

## Parameters
### Rendering Options
* **shortName** - Indicates whether to render short logger name (the part after the trailing dot character). Boolean Default: False