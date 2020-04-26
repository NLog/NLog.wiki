Writes log messages to the console with customizable coloring.

> Platforms Supported: **Limited** (Not available for Silverlight + NetStandard1.3)

There is also the simple [[Console-Target]] without any overhead from coloring.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="ColoredConsole"
          name="String"
          encoding="Encoding"
          layout="Layout"
          header="Layout"
          footer="Layout"
          useDefaultRowHighlightingRules="Boolean"
          errorStream="Boolean"
          enableAnsiOutput="Boolean"
          detectConsoleAvailable="Boolean"
          detectOutputRedirected="Boolean">
    <highlight-row backgroundColor="Enum" condition="Condition" foregroundColor="Enum"/><!-- repeated -->
    <highlight-word backgroundColor="Enum" foregroundColor="Enum" ignoreCase="Boolean"
                    regex="String" text="String" wholeWords="Boolean" compileRegex="Boolean"/><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].
## Parameters
### General Options
* **name** - Name of the target.

* **encoding** - File encoding name like "utf-8", "ascii" or "utf-16". See [Encoding class on MSDN](http://msdn.microsoft.com/en-us/library/system.text.encoding%28v=vs.110%29.aspx). Defaults to `Encoding.Default` (`UTF-8` on silverlight). Starting for NLog 4.0.

### Layout Options
* **layout** - Text to be rendered. [Layout](Layout) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`
* **header** - Header. [Layout](Layout)  
* **footer** - Footer. [Layout](Layout)

### Output Options
* **errorStream** - Indicates whether the error stream (stderr) should be used instead of the output stream (stdout). [Boolean](Data types) Default: False

* **detectConsoleAvailable** - Indicates whether the console target should disable itself when no console detected. Boolean Default: `false`
  > Introduced in NLog 4.3.10 with default: `true`, then NLog 4.4 changed default to `false`.

* **detectOutputRedirected** - Indicates whether the console target should disable coloring when it detects that `Console.IsOutputRedirected = true` (Skip coloring when pipe to file)
  > Introduced in NLog 4.6.7

* **enableAnsiOutput** - Enables output using ANSI Color Codes. Needed for e.g. Visual Studio Code.
  > Introduced in NLog 4.6

* **autoFlush** - Performs explicit flush after every console write. Useful if having redirected to custom console-stream that doesn't has autoflush enabled. Boolean. Default = False.
  > Introduced in NLog 4.6.3

### Performance Options
* **OptimizeBufferReuse** - Reduce logging overhead, by allowing buffer reuse. Default: `True`
  > Introduced with NLog v4.4.2. Default became `True` with NLog v4.5

### Highlighting Rules
* **useDefaultRowHighlightingRules** - Indicates whether to use default row highlighting rules. [Boolean](Data types) Default: True
The default rules are:
<table>
<thead>
<th>Condition</th><th>Foreground Color</th><th>Background Color</th>
</thead>
<tbody>
<tr><td>level == LogLevel.Fatal</td><td>Red</td><td>NoChange</td></tr>
<tr><td>level == LogLevel.Error</td><td>Yellow</td><td>NoChange</td></tr>
<tr><td>level == LogLevel.Warn</td><td>Magenta</td><td>NoChange</td></tr>
<tr><td>level == LogLevel.Info</td><td>White</td><td>NoChange</td></tr>
<tr><td>level == LogLevel.Debug</td><td>Gray</td><td>NoChange</td></tr>
<tr><td>level == LogLevel.Trace</td><td>DarkGray</td><td>NoChange</td></tr>
</tbody>
</table>

* **rowHighlightingRules** - The row highlighting rules. [Collection](Data types)  
Each collection item is represented by \<highlight-row /> element with the following attributes:
  * **backgroundColor** - Background color. Default: NoChange  
Possible values:
    * Black - Black Color (#000000).
    * Blue - Blue Color (#0000FF).
    * Cyan - Cyan Color (#00FFFF).
    * DarkBlue - Dark blue Color (#000080).
    * DarkCyan - Dark Cyan Color (#008080).
    * DarkGray - Dark Gray Color (#808080).
    * DarkGreen - Dark green Color (#008000).
    * DarkMagenta - Dark Magenta Color (#800080).
    * DarkRed - Dark Red Color (#800000).
    * DarkYellow - Dark Yellow Color (#808000).
    * Gray - Gray Color (#C0C0C0).
    * Green - Green Color (#00FF00).
    * Magenta - Magenta Color (#FF00FF).
    * NoChange - Don't change the color.
    * Red - Red Color (#FF0000).
    * White - White Color (#FFFFFF).
    * Yellow - Yellow Color (#FFFF00).

  * **condition** - Condition that must be met in order to set the specified foreground and background color. [Condition](Conditions) Required.  

  * **foregroundColor** - Foreground color. Default: NoChange  
Possible values:
    * Black - Black Color (#000000).
    * Blue - Blue Color (#0000FF).
    * Cyan - Cyan Color (#00FFFF).
    * DarkBlue - Dark blue Color (#000080).
    * DarkCyan - Dark Cyan Color (#008080).
    * DarkGray - Dark Gray Color (#808080).
    * DarkGreen - Dark green Color (#008000).
    * DarkMagenta - Dark Magenta Color (#800080).
    * DarkRed - Dark Red Color (#800000).
    * DarkYellow - Dark Yellow Color (#808000).
    * Gray - Gray Color (#C0C0C0).
    * Green - Green Color (#00FF00).
    * Magenta - Magenta Color (#FF00FF).
    * NoChange - Don't change the color.
    * Red - Red Color (#FF0000).
    * White - White Color (#FFFFFF).
    * Yellow - Yellow Color (#FFFF00).

* **wordHighlightingRules** - The word highlighting rules. [Collection](Data types)  
Each collection item is represented by \<highlight-word /> element with the following attributes:
  * **backgroundColor** - Background color. Default: NoChange  
  Possible values:
    * Black - Black Color (#000000).
    * Blue - Blue Color (#0000FF).
    * Cyan - Cyan Color (#00FFFF).
    * DarkBlue - Dark blue Color (#000080).
    * DarkCyan - Dark Cyan Color (#008080).
    * DarkGray - Dark Gray Color (#808080).
    * DarkGreen - Dark green Color (#008000).
    * DarkMagenta - Dark Magenta Color (#800080).
    * DarkRed - Dark Red Color (#800000).
    * DarkYellow - Dark Yellow Color (#808000).
    * Gray - Gray Color (#C0C0C0).
    * Green - Green Color (#00FF00).
    * Magenta - Magenta Color (#FF00FF).
    * NoChange - Don't change the color.
    * Red - Red Color (#FF0000).
    * White - White Color (#FFFFFF).
    * Yellow - Yellow Color (#FFFF00).

  * **foregroundColor** - Foreground color. Default: NoChange  
  Possible values:
    * Black - Black Color (#000000).
    * Blue - Blue Color (#0000FF).
    * Cyan - Cyan Color (#00FFFF).
    * DarkBlue - Dark blue Color (#000080).
    * DarkCyan - Dark Cyan Color (#008080).
    * DarkGray - Dark Gray Color (#808080).
    * DarkGreen - Dark green Color (#008000).
    * DarkMagenta - Dark Magenta Color (#800080).
    * DarkRed - Dark Red Color (#800000).
    * DarkYellow - Dark Yellow Color (#808000).
    * Gray - Gray Color (#C0C0C0).
    * Green - Green Color (#00FF00).
    * Magenta - Magenta Color (#FF00FF).
    * NoChange - Don't change the color.
    * Red - Red Color (#FF0000).
    * White - White Color (#FFFFFF).
    * Yellow - Yellow Color (#FFFF00).

  * **ignoreCase** - Indicates whether to ignore case when comparing texts. [Boolean](Data types)  Default: `false` 
  * **regex** - Regular expression to be matched. You must specify either text or regex.  
  * **text** - Text to be matched. You must specify either text or regex.  
  * **wholeWords** - Indicates whether to match whole words only. [Boolean](Data types) Default: `false`  
  * **compileRegex** - Introduced in NLog 4.3. Compiles the Regex. If `false`, the regex cache is used. Setting this to `true` can improve performance, but costs memory. Default: `false` 

### Programmatic example

```c#
var consoleTarget = new ColoredConsoleTarget();

var highlightRule = new ConsoleRowHighlightingRule();
highlightRule.Condition = ConditionParser.ParseExpression("level == LogLevel.Info");
highlightRule.ForegroundColor = ConsoleOutputColor.Green;
consoleTarget.RowHighlightingRules.Add(highlightRule);
```

### Microsoft Extension Logging AddConsole
The NLog Layout of the ColoredConsole-Target can be configured to match the output of the default MEL AddConsole().

See also [NLog Console and AddConsole](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-Console-and-AddConsole)

### Visual Studio Output window

The Visual Studio "Output Window" is bit tricky with colors. It is not a real console window - it just displays the console output from the application.

You could get colors by prefixing the message in your config:

- "Error: " - for errors - red
- "Warning: " - for warnings - orange


See [Stackoverflow](https://stackoverflow.com/a/54004318/201303)

Or use [The Visual Studio extension VSColorOutput](https://marketplace.visualstudio.com/items?itemName=MikeWard-AnnArbor.VSColorOutput) (VS2015-2019). Then you could also use the [regular Console target](https://github.com/NLog/NLog/wiki/Console-target).