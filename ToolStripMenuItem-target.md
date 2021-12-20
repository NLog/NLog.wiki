Logs text to Windows.Forms.ToolStripMenuItem property control of specified Name. 

> Platforms Supported: **.NetFramework + NETCore3.1 + NET5.0** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="ToolStripMenuItem"
          name="String"
          layout="Layout"
          itemName="Layout"
          toolStripName="Layout"
          formName="Layout" />
</targets>
```
Read more about using the [Configuration File](Configuration-file).

## Parameters
### General Options
* **name** - Name of the target.
### Layout Options

* **layout** - Layout used to format log messages. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`
### Form Options

* **itemName** - Layout that resolves to the name of the ToolStripItem to which NLog will log write log text. [Layout](Data-types) Required

* **toolStripName** - Layout that resolves to the name of ToolStrip that contains the ToolStripItem to which NLog will log write log text. [Layout](Data-types) Required.

* **formName** - Layout that resolves to the name of the Form on which the ToolStrip is located. [Layout](Data-types) 