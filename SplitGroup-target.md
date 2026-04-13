Writes log events to all wrapped targets. 

> Platforms Supported: **All**

 ℹ️ For better performance, specify targets directly on the logging rule, optionally using NLog variables.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="SplitGroup" name="String">
    <target xsi:type="wrappedTargetType" ... />
    <target xsi:type="wrappedTargetType" ... />
    ...
    <target xsi:type="wrappedTargetType" ... />
  </target>
</targets>
```
## Parameters
### General Options
* **name** - Name of the target.