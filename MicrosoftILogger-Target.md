Forwards messages to Microsoft Extensions Logging (MEL) ILogger-interface.

> Introduced with NLog.Extensions.Logging ver. 1.5.0

Target can be used in Azure functions for capturing output from existing components that already uses NLog Loggers.

Target can also be used for transforming standard log-messages into Json-output.

## Configuration Parameters
* **EventId** - Layout for rendering ILogger EventId [`Layout`](Data-types)
* **EventName** - Layout for rendering ILogger EventName [`Layout`](Data-types)
* **includeMdlc** - Include contents of the async [[MappedDiagnosticsLogicalContext|MDLC-Layout-Renderer]] dictionary. Boolean
* **ContextProperties** - Collection of additional context properties
  * **Name** - Name of context property
  * **Layout** - Value for the context property [`Layout`](Data-types)

### Example
```c#
var loggerTarget = new NLog.Extensions.Logging.MicrosoftILoggerTarget(azureILogger);
var nlogConfig = new NLog.Config.LoggingConfiguration();
nlogConfig.AddRuleForAllLevels(loggerTarget);
NLog.LogManager.Configuration = nlogConfig;
var nlogLogger = NLog.LogManager.GetCurrentClassLogger();
nlogLogger.Info("Hello {planet}", "Earth");
```

### Example with extra context properties
```c#
var loggerTarget = new NLog.Extensions.Logging.MicrosoftILoggerTarget(azureILogger);
loggerTarget.IncludeMdlc = true;
loggerTarget.ContextProperties.Add(new TargetPropertyWithContext("threadid", "${threadid}"));
loggerTarget.ContextProperties.Add(new TargetPropertyWithContext("hostname", "${hostname}"));

var nlogConfig = new NLog.Config.LoggingConfiguration();
nlogConfig.AddRuleForAllLevels(loggerTarget);
NLog.LogManager.Configuration = nlogConfig;
var nlogLogger = NLog.LogManager.GetCurrentClassLogger();
using (NLog.MappedDiagnosticsLogicalContext.SetScoped("TraceId", Guid.NewGuid())
{
   nlogLogger.Info("Hello {planet}", "Earth");
}
```

### Example with JsonLayout
```c#
var jsonLayout = new NLog.Layouts.JsonLayout();
jsonLayout.IncludeEventProperties = true;
var loggerTarget = new NLog.Extensions.Logging.MicrosoftILoggerTarget(azureILogger) { Layout = jsonLayout };
var nlogConfig = new NLog.Config.LoggingConfiguration();
nlogConfig.AddRuleForAllLevels(loggerTarget);
NLog.LogManager.Configuration = nlogConfig;
var nlogLogger = NLog.LogManager.GetCurrentClassLogger();
nlogLogger.Info("Hello {planet}", "Earth");
```
