A specialized layout that renders to Splunk JSON-format.

> Platforms Supported: **All** - Requires nuget-package [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network)

```xml
<target name="jsonFile" xsi:type="File" fileName="splunk-file.json" >
      <layout xsi:type="SplunkLayout" includeEventProperties="Boolean" excludeProperties="Comma-separated list (string)">
              <SplunkEvent name="threadid" layout="${threadid}" />
       </layout>
</target>
```
### Layout Options
* **SplunkHostName** - Splunk Message Host-field. Default = `${hostname}`

* **SplunkSourceName** - Splunk Message Source-field. Default = `${processname}`

* **SplunkSourceType** - Splunk Message SourceType-field. Default = `null`

* **SplunkIndex** - Splunk Message Index-field. Default = `null`

* **IncludeEventProperties** - Include all properties from the log events. Default = `true`.

* **IncludeScopeProperties** - Include all scope-properties from the ScopeContext. Default = `false`.

* **ExcludeEmptyProperties** - Exclude null/empty properties. Default = `false`.

* **ExcludeProperties** - Comma separated string with names which properties to exclude.

* **IncludeProperties** - Comma separated string with names which properties to explicitly include.

* **SplunkEvent**
  * **name** - Required. The name of the JSON-key
  * **layout** - The [layout](Layouts) for the JSON-value (Can be a nested JsonLayout)