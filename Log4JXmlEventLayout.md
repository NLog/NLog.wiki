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
* **appInfo** - AppInfo field. By default it's the friendly name of the current AppDomain.
  > Introduced in NLog 5.0
* **includeAllProperties** - Indicates whether to include contents of all the log-event properties. Boolean
  > Introduced in NLog 4.4.9
* **includeMdlc** - Indicates whether to include contents of the async [[MappedDiagnosticsLogicalContext|MDLC-Layout-Renderer]] dictionary. Boolean
  > Introduced in NLog 4.4.9. .NET 4.0 or 4.5 required.
* **includeMdc** - Indicates whether to include contents of the [[MappedDiagnosticsContext|MDC-Layout-Renderer]] dictionary. Boolean
  > Introduced in NLog 4.4.9
* **includeNdlc** - Indicates whether to include contents of the async [[NestedDiagnosticsLogicalContext|NDLC-Layout-Renderer]] stack. Boolean
  > Introduced in NLog 4.5
* **includeNdc** - Indicates whether to include contents of the [[NestedDiagnosticsContext|NDC-Layout-Renderer]] stack. Boolean
  > Introduced in NLog 4.5
* **includeSourceInfo** - Indicates whether to include source info (file name and line number) [Boolean](Data-types)  
  > Introduced in NLog 4.6.5
* **includeCallSite** - Indicates whether to include call site (class and method name) [Boolean](Data-types)
  > Introduced in NLog 4.6.5

* **parameters** - The collection of parameters. Each parameter contains a mapping between NLog layout and a named parameter.
   > Introduced in NLog 4.6.4

   Collection Each collection item is represented by `<parameter /`> element with the following attributes:
  * **layout** - Layout that should be use to calcuate the value for the parameter. Layout Required.
  * **name** - Viewer parameter name. Required.



## Remarks
This layout is not meant to be used explicitly. Instead you can use ${log4jxmlevent} layout renderer.