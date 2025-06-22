Writes log messages to the console. 

> Platforms Supported: **Limited** (Not available for NetStandard1.3)

There is also the colorful [[ColoredConsole-Target]] that can highlight single words or color entire rows.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Console"
          name="String"
          layout="Layout"
          footer="Layout"
          header="Layout"
          encoding="Encoding"
          stderr="Boolean"
          detectConsoleAvailable="Boolean"
          writeBuffer="Boolean" />
</targets>
```
Read more about using the [Configuration File](https://github.com/NLog/NLog/wiki/Configuration-file).

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Text to be rendered. [Layout](Layouts) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`
* **footer** - Footer. [Layout](Layouts)  
* **header** - Header. [Layout](Layouts)

### Console Options
* **encoding** - File encoding name like "utf-8", "ascii" or "utf-16". See [Encoding class on MSDN](http://msdn.microsoft.com/en-us/library/system.text.encoding%28v=vs.110%29.aspx). Defaults to `Encoding.Default`.
  > Introduced in NLog 4.0.

* **StdErr** - Indicates whether the error stream (stderr) should be used instead of the output stream (stdout). [Layout](data-types) Default: `false`
  > Before NLog v5.0 the property was named `error`.
  > Before NLog v6.0 the property was boolean instead of NLog [[Layout]]

* **detectConsoleAvailable** - Indicates whether the console target should disable itself when no console detected. [Boolean](data-types) Default: `false`
  > Introduced in NLog 4.3.10 with default: `true`, then NLog 4.4 changed default to `false`.

* **autoFlush** - Performs explicit flush after every console write. Useful if having redirected to custom console-stream that doesn't has autoflush enabled. Boolean. Default = False.
  > Introduced in NLog 4.6.3

* **ForceWriteLine** - Call `Console.WriteLine` instead of writing directly to buffer using `Console.Write`. Available if doing console-redirection that requires `Console.WriteLine`. Default: `False`.
  > Introduced with NLog v6.0 (Renamed `WriteBuffer` that was introduced in v4.6.8)

### Example
```xml
<target name="Console" xsi:type="Console"  layout="${longdate} ${logger} ${level} ${message}"/>
```