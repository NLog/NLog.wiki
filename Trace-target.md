Sends log messages through System.Diagnostics.Trace. 

> Platforms Supported: **Limited** (Not available for Silverlight + NetStandard1.3)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Trace" name="String" layout="Layout" />
</targets>
```

## Parameters
### General Options
* **name** - Name of the target.

### Output Options
* **layout** - Layout used to format log messages. Layout Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`
* **rawWrite** - Always use `Trace.WriteLine` independent of LogLevel. Default: `False`
  > Introduced with NLog 4.5, fixes the issue with output being prefixed with exe-filename. And helps Azure Streaming log.
* **EnableTraceFail** - Use `Trace.Fail` for LogLevel.Fatal, instead of `Trace.Error`. Default: 'False'
  > Introduced with NLog 4.7, avoids `Enviroment.FailFast` that can happen for default trace listener.

### Performance Options
* **OptimizeBufferReuse** - Reduce logging overhead, by allowing buffer reuse. Default: `True`
  > Introduced with NLog v4.4.2. Default became `True` with NLog v4.5

## Notes
Alternative targets for diagnostic output:
- [[DebugSystem-target]] for output to `System.Diagnostics.Debug`
- [[Debugger-target]] for output to `System.Diagnostics.Debugger.Log`
- [[OutputDebugString-target]] for output to `OutputDebugString` Win32 API