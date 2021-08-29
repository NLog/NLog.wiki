Sends log messages through System.Diagnostics.Debug. 

> Platforms Supported: **All** (Introduced with NLog 5.0)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="DebugSystem" name="String" layout="Layout" />
</targets>
```

## Parameters
### General Options
* **name** - Name of the target.

### Output Options
* **layout** - Layout used to format log messages. Layout Required
* **header** - Layout used to format header-output when initializing. Layout
* **footer** - Layout used to format footer-output when closing. Layout