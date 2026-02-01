Writes log messages to the attached managed debugger (Ex. Visual Studio Output Window). See also [System.Diagnostics.Debugger.Log](https://msdn.microsoft.com/en-us/library/system.diagnostics.debugger.log.aspx)

> Platforms Supported: **All**

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Debugger"
          name="String"
          footer="Layout"
          layout="Layout"
          header="Layout" />
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
* **name** - Name of the target.
* **layout** - Text to be rendered. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`
* **header** - Layout used to format header-output when initializing.
* **footer** - Layout used to format footer-output when closing. 
* **Category** - Layout used to format the category. Default: `${logger}`
  > Introduced with NLog v6.1
* **MaxMessageSize** - Max message length in characters before applying `OnOverflow`-action (0 means unlimited) . Default: `0`.
  > Introduced with NLog v6.1
* **OnOverflow** - Action to perform when max message size is exceeded. Default: `Split`
  > Introduced with NLog v6.1
  - `Truncate` - Truncate the message to fit.
  - `Split` - Split the big message into multiple log messages.
  - `Discard` - Discard the entire message.

### Examples
From [stackoverflow](https://stackoverflow.com/a/260576/767425) 
```xml
<targets>
  <target name="debugger" xsi:type="Debugger" layout="${logger}::${message}"/>
</targets>

<rules>
  <logger name="*" minlevel="Trace" writeTo="debugger" />
</rules>
```

## Notes
Alternative targets for diagnostic output:
- [[Trace-target]] for output to `System.Diagnostics.Trace`
- [[DebugSystem-target]] for output to `System.Diagnostics.Debug`
- [[OutputDebugString-target]] for output to `OutputDebugString` Win32 API