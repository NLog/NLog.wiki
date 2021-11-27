Allow one to to take an entire batch of logevents and group-by ex. request-identifier. Splitting the batch into individual emails / reports.

> Platforms Supported: **All**

## Configuration Syntax

```xml
<targets>
  <target xsi:type="GroupByWrapper"
          name="String"
          key="Layout">
    <target xsi:type="wrappedTargetType" ...target properties... />
  </target>
</targets>
```

## Parameters
* **Key** - Layout used for grouping the LogEvents into smaller batches.

## Example

```xml
  <target name="String" xsi:type="AutoFlushWrapper" condition="level >= LogLevel.Error" flushOnConditionOnly="true">
     <target xsi:type="BufferingWrapper" bufferSize="50" overflowAction="Discard">
         <target xsi:type="myTargetType" ...target properties... />
     </target>
  </target>
```

```xml
<targets>
  <target xsi:type="BufferingWrapper" name="Buffer" 

</targets>
```
