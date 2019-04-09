Besides the information included with the log message, then one can provide extra context information with the LogEvent.

- [${logger}](https://github.com/NLog/NLog/wiki/Logger-Layout-Renderer) - Name of the Logger-object used for writing LogEvent.
- [${level}](https://github.com/NLog/NLog/wiki/Level-Layout-Renderer) - LogEvent Level of importance.
- [${event-properties}](https://github.com/NLog/NLog/wiki/EventProperties-Layout-Renderer) - LogEvent Properties - Can be extracted from the log-message and parameters.
- [${mdlc}](https://github.com/NLog/NLog/wiki/MDLC-Layout-Renderer) - `MappedDiagnosticsLogicalContext` - Provide context properties for the current thread with async Task-support
  > Replaces `${mdc}`
- [${ndlc}](https://github.com/NLog/NLog/wiki/NDLC-Layout-Renderer) - `NestedDiagnosticsLogicalContext` - Provide scope detail for the current thread with async Task-support 
  > Replaces `${ndc}`

### LogEvent Properties
See [Structured logging](How-to-use-structured-logging) for more details of using the log-message to inject additional properties:

```c#
logger.Info("Say hello to {myProperty}", "myValue");
```

There is also the [[Fluent-API]], or one can provide them directly:

```c#
var logEvent = LogEventInfo() { Level = LogLevel.Info };
logEvent.Properties["myProperty"] = "myValue";
logger.Log(logEvent);
```

LogEvent Properties ca be rendered with `${event-properties:item=myProperty}`, [${all-event-properties}](https://github.com/NLog/NLog/wiki/All-Event-Properties-Layout-Renderer) or [JsonLayout](https://github.com/NLog/NLog/wiki/JsonLayout) with `IncludeAllProperties=true`.

### MappedDiagnosticsLogicalContext
Provide thread context property with the LogEvent:
```c#
using (NLog.MappedDiagnosticsLogicalContext.SetScoped("myProperty", Guid.NewGuid()))
{
   logger.Info("myLogEvent");
}
```
Thread Context Properties can be rendered with `${mdlc:item=myProperty}` or [JsonLayout](https://github.com/NLog/NLog/wiki/JsonLayout) with `IncludeMdlc=true`.

### NestedDiagnosticsLogicalContext
Provide thread scope with the LogEvent:
```c#
using (NLog.NestedDiagnosticsLogicalContext.Push("My Scope"))
{
   logger.Info("myLogEvent");
}
```
Thread Scope names can be rendered with `${ndlc}`.

### LayoutRenderers
NLog has a huge arsenal of LayoutRenderers that makes it easy to capture additional context information:

- [${gdc}](https://github.com/NLog/NLog/wiki/Gdc-layout-renderer) - `GlobalDiagnosticsContext` for global application properties.
- [${threadid}](https://github.com/NLog/NLog/wiki/ThreadId-Layout-Renderer) - ThreadId of the logging thread.
- [${ActivityId}](https://github.com/NLog/NLog/wiki/Trace-Activity-Id-Layout-Renderer) - CorrelationId
- [${processId}](https://github.com/NLog/NLog/wiki/ProcessId-Layout-Renderer) - ProcessId of the application.
- [${machinename}](https://github.com/NLog/NLog/wiki/Machinename-Layout-Renderer) - MachineName of the application.
- [More LayoutRenderers](https://nlog-project.org/config/?tab=layout-renderers)

### .NET Core logging

When using NLog.Extensions.Logging or NLog.Web.AspNetCore, you can also use `BeginScope` and [more advanced options](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-properties-with-Microsoft-Extension-Logging):

```c#
//note: render userId via ${mdlc:userid}
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Logon from {0}", request.UserId);
}

```

