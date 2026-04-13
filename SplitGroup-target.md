Writes log events to all targets. 

> Platforms Supported: **All**

 ℹ️ Better to specify multiple targets directly in the logging rule, than to use SplitGroup target since it has performance overhead.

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