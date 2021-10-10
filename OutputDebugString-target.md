Outputs log messages through the [OutputDebugString](https://msdn.microsoft.com/da-dk/library/windows/desktop/aa363362.aspx) Win32 API. That can be monitored using [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview) or [Harvester](https://github.com/cbaxter/Harvester)

> Platforms Supported: **All**

> NetStandard, Xamarin Android + iOS translates into [System.Diagnostics.Debug.WriteLine](https://msdn.microsoft.com/en-us/library/system.diagnostics.debug.writeline.aspx)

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
* **layout** - Layout used to format log messages. Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`

### Performance Options
* **OptimizeBufferReuse** - Reduce logging overhead, by allowing buffer reuse. Default: `True`
  > Introduced with NLog v4.4.2. Default became `True` with NLog v4.5

## Notes
Alternative targets for diagnostic output:
- [[Trace-target]] for output to `System.Diagnostics.Trace`
- [[DebugSystem-target]] for output to `System.Diagnostics.Debug`
- [[Debugger-target]] for output to `System.Diagnostics.Debugger.Log`