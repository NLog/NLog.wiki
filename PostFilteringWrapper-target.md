Filters buffered log entries based on a set of conditions that are evaluated on a group of events. 

> Platforms Supported: **All**

## Configuration Syntax
```xml
<targets>
  <target xsi:type="AsyncWrapper" name="String">
     <target xsi:type="PostFilteringWrapper" name="String" defaultFilter="Condition">
       <target xsi:type="wrappedTargetType" ...target properties... />
       <when exists="Condition" filter="Condition"/><!-- repeated -->
     </target>
  </target>
</targets>
```
## Parameters
### General Options
* **name** - Name of the target.

### Filtering Options
* **defaultFilter** - Default filter to be applied when no specific rule matches. [[Conditions]]

### Filtering Rules
* **rules** - The collection of filtering rules. The rules are processed top-down and the first rule that matches determines the filtering condition to be applied to log events. Collection  
Each collection item is represented by \<when /> element with the following attributes:  
  * _exists_ - Condition to be tested. [[Conditions]] Required.
  * _filter_ - Resulting filter to be applied when the condition matches. [[Conditions]] Required.

## Remarks
Before NLog 4.6.4 then the filtering only worked when using PostFilteringWrapper with some type of buffering target or wrapper, such as AsyncTargetWrapper, BufferingWrapper or ASPNetBufferingWrapper. It is still a good idea add the wrapper when using the **rules** filtering-logic (will inspect the entire batch when a single logevent matches _exists_).
```xml
<targets>
  <target name="file" xsi:type="BufferingWrapper" bufferSize="100">
    <target xsi:type="PostFilteringWrapper" defaultFilter="level &gt;= LogLevel.Info">
      <target xsi:type="File" fileName="${basedir}/file.txt" />
      <when exists="level &gt;= LogLevel.Warn" filter="level &gt;= LogLevel.Debug"/>
    </target>
  </target>
</targets>
```