Represents a string with embedded placeholders that can render contextual information. 

> Platforms Supported: **All**

## Configuration Syntax

`SimpleLayout` is used by default when nothing specified, so one can just write:

```xml
<targets>
  <target layout="${message}" />
</targets>
```

But one can explictly specify the `SimpleLayout`-type like this:

```xml
<targets>
  <target>
    <layout xsi:type="SimpleLayout" text="${message}" />
  </target>
</targets>
```

## Parameters

### Layout Options
* **text** - Layout text

## Remarks
The layout is not meant to be built explicitly from code, instead assign a string, e.g. `Layout l = "${longdate}|${level}|${logger}|${message}"`

The layout can be literal text, but can also contain Layout-Renderers like `${message}`. [List of Layout-Renderers](https://nlog-project.org/config/?tab=layout-renderers)

If wanting output in a more structured format like JSON, XML, CSV, etc. Then dedicated Layout-types are available: [List of Layouts](https://nlog-project.org/config/?tab=layouts)