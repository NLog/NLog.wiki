Lookup item in [Exception.Data](https://docs.microsoft.com/dotnet/api/system.exception.data)-Dictionary from Exception provided together with the LogEvent. See also [How to properly log exceptions](How-to-log-exceptions).

> Platforms Supported: **All** (Introduced with NLog 5.0)


## Configuration Syntax
```
${exceptiondata:item=String:format=String:BaseException=Boolean}
```

## Parameters

* **Item** - Item to lookup in [Exception.Data](https://docs.microsoft.com/dotnet/api/system.exception.data)
* **Format** - Format for conversion from object to string (`@` means serialize object properties into Json-format)
* **BaseException** - Render innermost Exception from Exception.GetBaseException(). Boolean. Default: `false`
* **FlattenException** - Automatically flatten [AggregateException](https://docs.microsoft.com/en-us/dotnet/api/system.aggregateexception) from async operations to extract its inner exceptions. Boolean. Default: `true`