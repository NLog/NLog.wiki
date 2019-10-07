## LogEvent Context Information
Rolf Kristensen edited this page on Apr 10 · 5 revisions

Besides the information included with the log message, then one can provide extra context information with the LogEvent.

    ${logger} - Name of the Logger-object used for writing LogEvent.
    ${level} - LogEvent Level of importance.
    ${exception} - Exception object included with the LogEvent.
    ${event-properties} - LogEvent Properties - Can be extracted from the log-message and parameters.
    ${mdlc} - MappedDiagnosticsLogicalContext - Provide context properties for the current thread with async Task-support

        Replaces ${mdc}

    ${ndlc} - NestedDiagnosticsLogicalContext - Provide scope detail for the current thread with async Task-support

        Replaces ${ndc}

### LogEvent Properties

See Structured logging for more details of using the log-message to inject additional properties:

logger.Info("Say hello to {myProperty}", "myValue");

There is also the Fluent-API, or one can provide them directly:

var logEvent = LogEventInfo() { Level = LogLevel.Info };
logEvent.Properties["myProperty"] = "myValue";
logger.Log(logEvent);

LogEvent Properties ca be rendered with ${event-properties:item=myProperty}, ${all-event-properties} or JsonLayout with IncludeAllProperties=true.

###  MappedDiagnosticsLogicalContext

Provide thread context property with the LogEvent:

using (NLog.MappedDiagnosticsLogicalContext.SetScoped("myProperty", Guid.NewGuid()))
{
   logger.Info("myLogEvent");
}

Thread Context Properties can be rendered with ${mdlc:item=myProperty} or JsonLayout with IncludeMdlc=true.

### NestedDiagnosticsLogicalContext

Provide thread scope with the LogEvent:

using (NLog.NestedDiagnosticsLogicalContext.Push("My Scope"))
{
   logger.Info("myLogEvent");
}

Thread Scope names can be rendered with ${ndlc}.

### LayoutRenderers

NLog has a huge arsenal of LayoutRenderers that makes it easy to capture additional context information:

    ${gdc} - GlobalDiagnosticsContext for global application properties.
    ${threadid} - ThreadId of the logging thread.
    ${ActivityId} - CorrelationId
    ${processId} - ProcessId of the application.
    ${machinename} - MachineName of the application.
    More LayoutRenderers

### .NET Core logging

When using NLog.Extensions.Logging or NLog.Web.AspNetCore, you can also use BeginScope and more advanced options:

//note: render userId via ${mdlc:userid}
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Logon from {0}", request.UserId);
}
