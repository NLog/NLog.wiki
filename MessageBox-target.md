Pops up log messages as message boxes. 

> Platforms Supported: **.NetFramework + NETCore3.1 + NET5.0** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="MessageBox" name="String" layout="Layout" caption="Layout" />
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Layout used to format log messages. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`

### UI Options
* **caption** - Message box title. [Layout](Data-types)