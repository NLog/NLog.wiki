Beside putting all the info in the log message, there are several ways to track some context.

For global, or global on thread-level, there are the classes `GlobalDiagnosticsContext` (GDC), 
`MappedDiagnosticsContext` (MDC) and  `MappedDiagnosticsLogicalContext` (MDLC).
With those classes you could set or unset values at that scope. 

On log event level it's advised to use [Structured logging](How-to-use-structured-logging).
Another option is use the `Properties` dictionary on the `LogEventInfo`.

At last there are the `NestedDiagnosticsContext` (NDC) and `NestedDiagnosticsLogicalContext` (NDLC), use them for scoped context.




## Advise

- When you need the context for all threads, use the [GDC](Gdc-Layout-Renderer). 
- When you need the context for one thread, use the [MDC](MDC-Layout-Renderer). 
- When you work with async, use the [MDLC](MDLC-Layout-Renderer).
- When tracking scoped work, use [NDC](NDC-Layout-Renderer) or [NDLC](NDLC-Layout-Renderer)
- If the context is different for every message, use [Structured logging](How-to-use-structured-logging) or the [Log event properties](EventProperties-Layout-Renderer)

## Examples
```c#
 // global, render with ${gdc:myDataBase}
GlobalDiagnosticsContext.Set("myDataBase","someValue");

// current thread, render with ${mdc:myProperty}
MappedDiagnosticsContext.Set("myProperty","someValue"); 

// current thread including async, render with ${mdlc:myProperty}
MappedDiagnosticsLogicalContext.Set("myProperty", "someValue");

// scoped with NDLC
using (NLog.NestedDiagnosticsLogicalContext.Push("Outer Scope"))
{
   Logger.Info("Hello Outer");
   await InnerOperationAsync();
}

// structured logging with message templates
// render with ${event-properties:item=userid}
_logger.LogDebug("Logon from {userid}", request.UserId); 
```

### .NET Core logging

When using NLog.Extensions.Logging or NLog.Web.AspNetCore, you could also use `BeginScope` and [more advanced options](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-properties-with-Microsoft-Extension-Logging):

```c#
//note: render userId via ${mdlc:userid}
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Logon from {0}", request.UserId);
}

```

