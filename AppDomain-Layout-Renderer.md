Render the application domain name.

> Platforms Supported: **All** (Fake AppDomain used for NetStandard)

## Configuration Syntax
```
${appdomain:format=Format}
```

## Parameters

### Rendering Options

* **format** - The formating.  Default to `Long`.
possible options:
  * _Long_ - default. The id as four number digit, colon, friendlyname. E.g. 0003:NLog.UnitTests
  * _Short_ - Only the id as two number digit, like "03".
  * _Friendly_ - Just the AppDomain FriendlyName. E.g. NLog.UnitTests
    > Introduced with NLog v5.2.7
  * or custom like {0} -  {1}. The first parameter is the"AppDomain.Id", the second is the "AppDomain.FriendlyName". Note: use escaping of the brackets. See examples.


## Example
Examples in the .config

```xml
${appdomain} //e.g. 0003:NLog.UnitTests
${appdomain:format=short} //e.g. 03
${appdomain:format=long} //e.g. 0003:NLog.UnitTests
${appdomain:format={1\} - {0\}} //e.g. NLog.UnitTests - 3
```