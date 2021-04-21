Besides the information included with the log message, then there are several options for capturing additional local context state with the LogEvent:

- [${logger}](Logger-Layout-Renderer) - Name of the Logger-object used for writing LogEvent.
- [${level}](Level-Layout-Renderer) - LogEvent Level of importance / severity.
- [${exception}](Exception-layout-renderer) - Exception object included with the LogEvent.
- [${event-properties}](EventProperties-Layout-Renderer) - LogEvent Properties - Can added explicitly or extracted from the log-message and parameters using [structured logging](https://github.com/NLog/NLog/wiki/How-to-use-structured-logging).
- [${activityid}](Trace-Activity-Id-Layout-Renderer) - `System.Diagnostics.Trace.CorrelationManager.ActivityId` allows you to assign and capture correlation-id / request-id. Alternative one can use [${aspnet-TraceIdentifier}](https://github.com/NLog/NLog/wiki/AspNetTraceIdentifier-Layout-Renderer)
- [${mdlc}](MDLC-Layout-Renderer) - `MappedDiagnosticsLogicalContext` - Provide context properties for the current thread with async Task-support
  > Replaces `${mdc}`
- [${ndlc}](NDLC-Layout-Renderer) - `NestedDiagnosticsLogicalContext` - Provide scope detail for the current thread with async Task-support 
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

It is also possible to inject properties into the Logger-object, so they are always added:
```c#
logger.WithProperty("myProperty", "myValue").Info("Hello"); // NLog 4.6.3+
```

LogEvent Properties can be rendered with `${event-properties:item=myProperty}`, [${all-event-properties}](All-Event-Properties-Layout-Renderer) or [JsonLayout](JsonLayout) with `IncludeAllProperties=true`.

In the config you need:
```
${event-properties:myProperty}
```

### MappedDiagnosticsLogicalContext
Handles thread context properties for a scope. Ex. assigning RequestId for the method-call-scope:
```c#
using (NLog.MappedDiagnosticsLogicalContext.SetScoped("myRequestId", Guid.NewGuid()))
{
   logger.Info("myLogEvent");
}
```
Thread Context Properties can be rendered with [${mdlc:item=myRequestId}](MDLC-Layout-Renderer) or [JsonLayout](JsonLayout) with `IncludeMdlc=true`.

> Note when using Microsoft Extension Logging `ILogger.BeginScope` with NLog.Extension.Logging, then it will automatically update NLog MDLC with provided properties.

### NestedDiagnosticsLogicalContext
Handles thread context naming of a scope. Ex. assigning MethodName for the method-call-scope:
```c#
using (NLog.NestedDiagnosticsLogicalContext.Push("myMethodName"))
{
   logger.Info("myLogEvent");
}
```
Thread Scope names can be rendered with [${ndlc}](NDLC-Layout-Renderer).

> Note when using Microsoft Extension Logging `ILogger.BeginScope` with NLog.Extension.Logging, then it will automatically update NLog NDLC with provided scope-name.

### LayoutRenderers
NLog has a huge arsenal of LayoutRenderers that makes it easy to capture additional context information:

- [${gdc}](Gdc-layout-renderer) - `GlobalDiagnosticsContext` for global application properties.
- [${aspnet-item}](AspNetItem-layout-renderer) - Lookup value from [HttpContext.Items](https://docs.microsoft.com/dotnet/api/microsoft.aspnetcore.http.httpcontext.items) dictionary.
- [${threadid}](ThreadId-Layout-Renderer) - ThreadId of the logging thread.
- [${ActivityId}](Trace-Activity-Id-Layout-Renderer) - CorrelationId
- [${processId}](ProcessId-Layout-Renderer) - ProcessId of the application.
- [${machinename}](Machinename-Layout-Renderer) - MachineName of the application.
- [More LayoutRenderers](https://nlog-project.org/config/?tab=layout-renderers)

### .NET Core logging

When using NLog.Extensions.Logging or NLog.Web.AspNetCore, you can also use `BeginScope` and [more advanced options](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-properties-with-Microsoft-Extension-Logging):

```c#
//note: render userId via ${mdlc:userid}
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Start process {ProccessName}, "Main");
}

```


### Context for Code or HttpContext

Need other context from code or from the [HttpContext](https://nlog-project.org/config/?tab=layout-renderers&search=package:nlog.web.aspnetcore) (ASP.NET or ASP.NET Core). You could write a custom layout renderer with a single line, see [How to write a custom layout renderer](How-to-write-a-custom-layout-renderer).


