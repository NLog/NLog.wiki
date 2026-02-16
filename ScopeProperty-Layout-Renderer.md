ScopeContext Properties are stored in the thread execution context. Similar to "Mapped Diagnostic Context" (MDC) in Log4j.

> Platforms Supported: **All** (AsyncLocal is used for NetStandard and Net46, but older platforms uses `Remoting.Messaging.CallContext`)

> Introduced with NLog 5.0 that merges [${MDC}](MDC-Layout-Renderer) + [${MDLC}](MDLC-Layout-Renderer) + [${NDC}](NDC-Layout-Renderer) + [${NDLC}](NDLC-Layout-Renderer) into an unified ScopeContext.

It enables one to assign one or more named properties to the active scope (Ex. a request CorrelationId). Then all logger-events created within the scoped logical context, can automatically include the scope-properties in the ouput without specifying with each LogEvent. The specified scope properties will automatically flow together with async Tasks.

See also [NLog Context](Context) and [${scopenested}](ScopeNested-Layout-Renderer) and [${scopetiming}](ScopeTiming-Layout-Renderer) and [${all-event-properties:includeScopeProperties=true}](All-Event-Properties-Layout-Renderer)

## Configuration Syntax
```
${scopeproperty:item=String}
```

## Parameters
* **item** - Name of the item. Lookup is case-insensitive. _Required._
* **format** - Format string for conversion into string. Possible to use `@` for Json.
* **culture** - Format provider for conversion into string.

## Example

```c#
using (NLog.ScopeContext.PushProperty("PropertyName", "PropertyValue")) 
{
    Logger.Info("Hello World"); // LogEvent can use ${scopeproperty:PropertyName} in target output
}
// "PropertyName" items has been removed from current context
```

The NLog `Logger` can also be used for updating the ScopeContext:
```c#
var logger = NLog.LogManager.GetCurrentClassLogger();
using (logger.PushScopeProperty("PropertyName", "PropertyValue")) 
{
    logger.Info("Hello World"); // LogEvent can use ${scopeproperty:PropertyName} in target output
}
```

### .NET Core logging

When using NLog.Extensions.Logging or NLog.Web.AspNetCore, you can also use `BeginScope` and [more advanced options](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-properties-with-Microsoft-Extension-Logging):

```c#
//note: render userId via ${scopeproperty:userid}
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Start process {ProccessName}", "Main");
}
```

NLog.Extensions.Logging v5.3.7 adds support for using ValueTuple for single scope-property (better performance):
```c#
//note: render userId via ${scopeproperty:userid}
using (_logger.BeginScope(("userid", request.UserId)))
{
   _logger.LogDebug("Start process {ProccessName}", "Main");
}
```

### Fallback to default value

When ScopeContext Property cannot be found (or has blank value), then one use [whenEmpty](WhenEmpty-Layout-Renderer) to specify fallback value:
```xml
${scope-property:UserId:whenEmpty=42}
```