A specialized layout that renders Log4j-compatible XML events. 

> Platforms Supported: **All**

## Configuration Syntax
```xml
<targets>
  <target xsi:type="SomeTarget">
    <layout xsi:type="Log4JXmlEventLayout" includeAllProperties="true">
       <parameter name="processId" value="${processid}" />
    </layout>
  </target>
</targets>
```

## Parameters
* **includeMdc** - Indicates whether to include contents of the [[MappedDiagnosticsContext|MDC-Layout-Renderer]] dictionary. Boolean
  > Introduced in NLog 4.4.9
* **includeNdc** - Indicates whether to include contents of the [[MappedDiagnosticsContext|NDC-Layout-Renderer]] stack. Boolean
  > Introduced in NLog 4.5
* **includeMdlc** - Indicates whether to include contents of the async [[MappedDiagnosticsLogicalContext|MDLC-Layout-Renderer]] dictionary. Boolean
  > Introduced in NLog 4.4.9. .NET 4.0 or 4.5 required.
* **includeNdlc** - Indicates whether to include contents of the async [[NestedDiagnosticsLogicalContext|NDLC-Layout-Renderer]] stack. Boolean
  > Introduced in NLog 4.5
* **includeAllProperties** - Indicates whether to include contents of all the log-event properties. Boolean
  > Introduced in NLog 4.4.9
* **parameters** - The collection of parameters. Each parameter contains a mapping between NLog layout and a named parameter.
   > Introduced in NLog 4.6.4

   Collection Each collection item is represented by `<parameter /`> element with the following attributes:
  * **layout** - Layout that should be use to calcuate the value for the parameter. Layout Required.
  * **name** - Viewer parameter name. Required.



## Remarks
This layout is not meant to be used explicitly. Instead you can use ${log4jxmlevent} layout renderer.