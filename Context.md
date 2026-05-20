Besides the information included with the log message, then there are several options for capturing additional local context state with the LogEvent:

- [${logger}](Logger-Layout-Renderer) - Name of the Logger-object used for writing LogEvent.
- [${level}](Level-Layout-Renderer) - LogEvent Level of importance / severity.
- [${exception}](Exception-layout-renderer) - Exception object included with the LogEvent.
- [${event-properties}](EventProperties-Layout-Renderer) - LogEvent Properties - From [Structured logging](https://github.com/NLog/NLog/wiki/How-to-use-structured-logging) or explicity added to `LogEventInfo.Properties`.
- [${gdc}](Gdc-Layout-Renderer) - Global Diagnostic Context for application-wide static context assigned at startup.
- [${scopeproperty}](ScopeProperty-Layout-Renderer) - Provide context properties for the current thread with async Task-support
  > Replaces the legacy [${mdlc}](MDLC-Layout-Renderer) and [${mdc}](MDC-Layout-Renderer) from before NLog 5.0
- [${scopenested}](ScopeNested-Layout-Renderer) - Provide nested scope details for the current thread with async Task-support 
  > Replaces the legacy [${ndlc}](NDLC-Layout-Renderer) and [${ndc}](NDC-Layout-Renderer) from before NLog 5.0
- [${activity:TraceId}](https://github.com/NLog/NLog.DiagnosticSource) - Using System.Diagnostics.Activity.Current for OpenTelemetry TraceId / SpanId.
- [${aspnet-item}](AspNet-HttpContext-Item-Layout-Renderer) - ASP.NET Item variable from HttpContext.Items dictionary.

[More LayoutRenderers](https://nlog-project.org/config/?tab=layout-renderers)

### LogEvent Properties
See [Structured logging](How-to-use-structured-logging) for more details of using the log-message to inject additional properties:

```c#
logger.Info("Say hello to {myProperty}", "myValue");
```

One can also use the [[Fluent-Logger-API]]:
```c#
logger.ForInfoEvent().Message("Hello").Property("myProperty", "myValue").Log();
```

Or explicitly create the LogEvent:
```c#
var logEvent = LogEventInfo() { Level = LogLevel.Info };
logEvent.Properties["myProperty"] = "myValue";
logger.Log(logEvent);
```

It is also possible to inject properties into the Logger-object, so they are always added:
```c#
logger.WithProperty("myProperty", "myValue").Info("Hello"); // NLog 4.6.3+
```

LogEvent Properties can be rendered with `${event-properties:item=myProperty}`, [${all-event-properties}](All-Event-Properties-Layout-Renderer) or [JsonLayout](JsonLayout).

### ScopeContext Properties
Handles thread context properties for a scope. Ex. assigning RequestId for the method-call-scope:
```c#
using (NLog.ScopeContext.PushProperty("myRequestId", Guid.NewGuid()))
{
   logger.Info("myLogEvent");
}
```
Thread Context Properties can be rendered with [${scopeproperty:item=myRequestId}](ScopeProperty-Layout-Renderer) or [JsonLayout](JsonLayout) with `IncludeScopeProperties=true`.

> Note when using Microsoft Extension Logging `ILogger.BeginScope` with NLog.Extension.Logging, then it will automatically update NLog ScopeContext with provided properties.

### ScopeContext Nested States
Handles thread context naming of a scope. Ex. assigning MethodName for the method-call-scope:
```c#
using (NLog.ScopeContext.PushNestedState("myMethodName"))
{
   logger.Info("myLogEvent");
}
```
Thread Scope names can be rendered with [${scopenested}](ScopeNested-Layout-Renderer).

> Note when using Microsoft Extension Logging `ILogger.BeginScope` with NLog.Extension.Logging, then it will automatically update NLog ScopeContext with provided scope-name.

### .NET Core logging

When using NLog.Extensions.Logging or NLog.Web.AspNetCore, you can also use `BeginScope` and [more advanced options](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-properties-with-Microsoft-Extension-Logging):

```c#
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Hello {World}", "Earth"); // Render userId via ${scopeproperty:userid} in target output
}
```

NLog.Extensions.Logging v5.3.7 adds support for using ValueTuple for single scope-property (better performance):
```c#
using (_logger.BeginScope(("userid", request.UserId)))
{
   _logger.LogDebug("Hello {World}", "Earth"); // Render userId via ${scopeproperty:userid} in target output
}
```

### Context for Code or HttpContext

Need other context from code or from the [HttpContext](https://nlog-project.org/config/?tab=layout-renderers&search=package:nlog.web.aspnetcore) (ASP.NET or ASP.NET Core). You could write a custom layout renderer with a single line, see [How to write a custom layout renderer](How-to-write-a-custom-layout-renderer).