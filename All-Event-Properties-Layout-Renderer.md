Log event all context data. 

> Platforms Supported: **All**

> Introduced in NLog v4.0.

To log one property, use [`${event-properties}`](https://github.com/NLog/NLog/wiki/EventProperties-Layout-Renderer).

## Configuration Syntax

```xml
${all-event-properties:format=String:separator=String:includeCallerInformation=Boolean:includeEmptyValues=boolean}
```

## Parameters

### Rendering Options

* **format** - How key/value pairs will be formatted. The placeholder used to define placement of the key is, `[key]`, and the placeholder for value is, `[value]`.
  * Default value: `[key]=[value]`
* **separator** - The string that will be used to separate key/value pairs.
  * Default value: `, `
* **includeCallerInformation** - Also render the caller information attributes? Introduced in NLog 4.1 (Net45 required)
  * Default value: `false`
* **includeEmptyValues** - include empty values? A value is empty when null or in case of a string, null or empty string. Introduced in NLog 4.6.4.
  * Default value: `false`

## Examples

See [[EventProperties-Layout-Renderer#example]]