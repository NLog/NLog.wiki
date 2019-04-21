Writes log events to all targets. 

> Platforms Supported: **All**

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