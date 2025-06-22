Outputs the `Trace.CorrelationManager.ActivityId` as trace correlation id. 

> Platforms Supported: **All** (Since NLog 6.0 then nuget-package [NLog.Targets.Trace](https://www.nuget.org/packages/NLog.Targets.Trace) is required)

> Introduced in NLog v4.1.

## Configuration Syntax
```xml
${activityid}
```

## Remarks

> ⚠️ [Trace.CorrelationManager.ActivityId](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.correlationmanager.activityid) is now considered legacy and instead replaced by [System.Diagnostics.Activity](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.activity). See also: [${activity}](https://github.com/NLog/NLog.DiagnosticSource)

If the `Trace.CorrelationManager.ActivityId` is equal to `Guid.Empty`, then appends `String.Empty`, otherwise appends `Trace.CorrelationManager.ActivityId` as separated by hyphens according to the `CultureInfo.InvariantCulture`. 

## Example

For an ASP.NET IIS application, initialize the `Trace.CorrelationManager.ActivityId` in the `Global.asax.cs`, `Application_BeginRequest` event:

```c#
    protected void Application_BeginRequest(object sender, EventArgs e)
    {
        ...
        if (Trace.CorrelationManager.ActivityId == Guid.Empty)
        {
            Trace.CorrelationManager.ActivityId = Guid.NewGuid();
        }
    }
```
Notice IIS Express might automatically setup `ActivityId` without needing the above code.