Outputs log messages through the [OutputDebugString](https://msdn.microsoft.com/da-dk/library/windows/desktop/aa363362.aspx) Win32 API. That can be monitored using [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview) or [Harvester](https://github.com/cbaxter/Harvester)

> Platforms Supported: **Limited** - Requires Windows and since NLog 5.0 then also nuget-package [NLog.OutputDebugString](https://www.nuget.org/packages/NLog.OutputDebugString/)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="OutputDebugString" name="String" layout="Layout" />
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Layout used to format log messages. Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`
* **header** - Layout used to format header-output when initializing. Layout
  > Introduced with NLog 5.0
* **footer** - Layout used to format footer-output when closing. Layout
  > Introduced with NLog 5.0

## Notes
Alternative targets for diagnostic output:
- [[Trace-target]] for output to `System.Diagnostics.Trace`
- [[DebugSystem-target]] for output to `System.Diagnostics.Debug`
- [[Debugger-target]] for output to `System.Diagnostics.Debugger.Log`