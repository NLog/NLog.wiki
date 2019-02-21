A specialized layout that renders to XML.

Added in NLog 4.6

```xml
<target name="xmlFile" xsi:type="File" fileName="${logFileNamePrefix}.xml" >
      <layout xsi:type="XmlLayout" includeAllProperties="Boolean" elementName='logevent'>
              <attribute name="time" layout="${longdate}" />
              <attribute name="level" layout="${level:upperCase=true}"/>
              <element elementName="message" elementValue="${message}" />
       </layout>
</target>
```

This would write: 

```xml
<logevent time="2010-01-01 12:34:56.0000" level="ERROR">
   <message>hello, world</message>
</logevent>
```

## Parameters
* **ElementName**
* **ElementValue**
* **ElementEncode**
* **Element**
  * **ElementName**
  * **ElementValue**
  * **etc.**
* **ElementValue**
* **Attribute**
  * **Name**
  * **Layout**
  * **Encode**
  * **IncludeEmptyValue**
* **IndentXml** - Insert newlines and simplistic indention of output. Boolean
* **IncludeMdc** - Indicates whether to include contents of the [[MappedDiagnosticsContext|MDC-Layout-Renderer]] dictionary. Boolean
* **IncludeMdlc** - Indicates whether to include contents of the async [[MappedDiagnosticsLogicalContext|MDLC-Layout-Renderer]] dictionary. Boolean
* **IncludeAllProperties** - Include all events properties of a logevent? default: `false`.
* **IncludeEmptyValue**
* **PropertiesElementName**
* **PropertiesElementKeyAttribute**
* **PropertiesElementValueAttribute**
* **PropertiesCollectionItemName**
* **MaxRecursionLimit** - How far should the XML serializer follow object references before backing off. Integer. Default `1` (0 = No object reflection)
