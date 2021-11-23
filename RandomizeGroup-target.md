Sends log messages to a randomly selected target. 

> Platforms Supported: **All**

## Configuration Syntax
```xml
<targets>
  <target xsi:type="RandomizeGroup" name="String">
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