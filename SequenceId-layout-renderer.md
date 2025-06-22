The log sequence id (Reset to zero on application restart)

> Platforms Supported: **All** 

> Introduced in NLog v4.5

Alternative use [${counter:sequence=global}](Counter-layout-renderer) or [${guid:GeneratedFromLogEvent=true}](Guid-Layout-Renderer)

## Configuration syntax
```
${sequenceid}
```