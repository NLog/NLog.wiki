Only outputs the inner layout when [event properties](../wiki/EventProperties-Layout-Renderer) from structured logging are included with the logevent. 

> Platforms Supported: **All**

## Configuration Syntax
```
${onHasProperties:inner=Layout}
```

## Parameters
### Transformation Options
* **inner** - Wrapped layout. Layout

## Example:
```xml
${onHasProperties:, Properties\: ${all-event-properties}}
```