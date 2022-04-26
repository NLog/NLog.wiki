A specialized layout that renders Log4j-compatible XML events. 

> Platforms Supported: **All**

Notice that [[NLogViewer-target]] works as a combined solution for sending Log4j-XML events over TCP / UDP / HTTP.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="SomeTarget">
    <layout xsi:type="Log4JXmlEventLayout" includeEventProperties="true">
       <parameter name="processId" value="${processid}" />
    </layout>
  </target>
</targets>
```

## Parameters
* **appInfo** - AppInfo field. By default it's the friendly name of the current AppDomain.
  > Introduced in NLog 5.0

* **loggerName** - Logger field. By default it's the output of `${logger}`
  > Introduced in NLog 5.0

* **IncludeEventProperties**  - Include all events properties of a logevent? Default: `true`.
  > Before NLog 5.0 option was named **IncludeAllProperties** with Default: `false`
* **IncludeScopeProperties** - Indicates whether to include [[ScopeContext Properties|ScopeProperty-Layout-Renderer]] dictionary. Default: `false`.
  > Before NLog 5.0 option was named **IncludeMdlc** or **IncludeMdc** 

* **IncludeScopeNested**  - Indicates whether to include [[ScopeContext Nested Stack|ScopeNested-Layout-Renderer]] as NDC. Default: `false`.
  > Before NLog 5.0 option was named **IncludeNdlc**

* **ScopeNestedSeparator**  - NDC item separator. Default:
  > Before NLog 5.0 option was named **NdlcItemSeparator**

* **includeNdc** - Indicates whether to include [[ScopeContext Nested Stack|ScopeNested-Layout-Renderer]]. Default: `false`.
* **ndcItemSeparator** - NDC item separator. Default: 
* **includeSourceInfo** - Indicates whether to include source info (file name and line number). Default: `false`.
  > Introduced in NLog 4.6.5
* **includeCallSite** - Indicates whether to include call site (class and method name). Default: `false`.
  > Introduced in NLog 4.6.5

* **includeNLogData** - Indicates whether to include NLog-specific extensions to log4j schema. Default: `false`.
  > Before NLog 5.0 option had Default: `true`.

* **WriteThrowableCData** - Write Exception as CDATA in log4j:throwable xml-element (Not supported by all viewers). Default: `false`.
  > Introduced in NLog 5.0

* **parameters** - The collection of parameters. Each parameter contains a mapping between NLog layout and a named parameter.
   > Introduced in NLog 4.6.4

   Collection Each collection item is represented by `<parameter /`> element with the following attributes:
  * **layout** - Layout that should be use to calcuate the value for the parameter. Layout Required.
  * **name** - Viewer parameter name. Required.


## Remarks
This layout is not meant to be used explicitly. Instead you can use ${log4jxmlevent} layout renderer.