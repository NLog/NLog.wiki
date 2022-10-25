Only outputs the inner layout when [event properties](../wiki/EventProperties-Layout-Renderer) from structured logging are included with the logevent. 

> Platforms Supported: **All**

> Introduced with NLog 4.7

## Configuration Syntax
```
${onHasProperties:inner=Layout}
```

## Parameters
### Transformation Options
* **inner** - Wrapped layout. Layout
* **else** - Layout if the condition is not true (introduced in NLog 5.0.5)

## Example:
```xml
${onHasProperties:, Properties\: ${all-event-properties}}
```