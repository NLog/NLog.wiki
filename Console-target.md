Writes log messages to the console. 

> Platforms Supported: **Limited** (Not available for Silverlight + NetStandard1.3)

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
          error="Boolean"
          detectConsoleAvailable="Boolean"
          writeBuffer="Boolean" />
</targets>
```
Read more about using the [Configuration File](https://github.com/NLog/NLog/wiki/Configuration-file).

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Text to be rendered. [Layout](Layouts) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`
* **footer** - Footer. [Layout](Layouts)  
* **header** - Header. [Layout](Layouts)

### Performance Options
* **OptimizeBufferReuse** - Reduce logging overhead, by allowing buffer reuse. Default: `True`
  > Introduced with NLog v4.4.2. Default became `True` with NLog v4.5

* **WriteBuffer** - Instead of calling `Console.WriteLine` then it writes buffer directly to `Console.Write`. When combined with AsyncWrapper it will allow batching and double output performance. Useful when redirecting console in cloud-function. Default: `False`.
  > Introduced with NLog v4.6.8

### Console Options
* **encoding** - File encoding name like "utf-8", "ascii" or "utf-16". See [Encoding class on MSDN](http://msdn.microsoft.com/en-us/library/system.text.encoding%28v=vs.110%29.aspx). Defaults to `Encoding.Default` (`UTF-8` on silverlight).
  > Introduced in NLog 4.0.

* **error** - Indicates whether to send the log messages to the standard error instead of the standard output. [Boolean](data-types) Default: `false`

* **detectConsoleAvailable** - Indicates whether the console target should disable itself when no console detected. [Boolean](data-types) Default: `false`
  > Introduced in NLog 4.3.10 with default: `true`, then NLog 4.4 changed default to `false`.

* **autoFlush** - Performs explicit flush after every console write. Useful if having redirected to custom console-stream that doesn't has autoflush enabled. Boolean. Default = False.
  > Introduced in NLog 4.6.3

### Example
```xml
<target name="Console" xsi:type="Console"  layout="${longdate} ${callsite} ${level} ${message}"/>
```