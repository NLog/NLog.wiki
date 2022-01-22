A specialized layout that renders to JSON-Array

> Platforms Supported: **All**

> Introduced with NLog 5.0

```xml
<target name="jsonFile" xsi:type="File" fileName="log-file.json" >
      <layout xsi:type="JsonLayoutArray">
            <item type='SimpleLayout' text='${longdate}' />
            <item type='SimpleLayout' text='${level}' />
            <item type='SimpleLayout' text='${message}' />
       </layout>
</target>
```

This would write: 

```json
[ "2010-01-01T12:34:56Z", "Info", "hello world" ]
```

## Parameters
* **Items**
  * **type** - Required. The type of `Layout` (Ex. `SimpleLayout`, `JsonLayout`, etc.)
* **suppressSpaces** - Enable to suppress extra spaces in the output JSON. Disabled by default.
   > Introduced in NLog 4.1
* **renderEmptyObject** - Gets or sets the option to render the empty object value `{}`, default `true`.
   > Introduced in NLog 4.3.7