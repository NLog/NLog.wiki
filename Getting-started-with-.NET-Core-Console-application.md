The NLog Logging Provider integrates with the Microsoft.Extensions.Logging (MEL) infrastructure, so log messages written through `Microsoft.Extensions.Logging` are processed by NLog.

Application code can continue using `ILogger<T>` while NLog handles log routing, formatting, and writing logs to configured targets.

This guide shows how to configure NLog as a logging provider for a .NET console application.

## 1. Install NLog

Install the [NLog.Extensions.Logging](https://www.nuget.org/packages/NLog.Extensions.Logging) NuGet package:

> dotnet add package NLog.Extensions.Logging

## 2. Register NLog Logging Provider

Create a `LoggerFactory` and include `AddNLog()`:

```csharp
using Microsoft.Extensions.Logging;
using NLog.Extensions.Logging;

using var loggerFactory = LoggerFactory.Create(builder =>
{
    // Remove default Microsoft logging providers
    builder.ClearProviders();
    // Register NLog
    builder.AddNLog();
});

var logger = loggerFactory.CreateLogger<Program>();
logger.LogInformation("Application started.");
```

`AddNLog()` registers NLog as the logging provider for the `Microsoft.Extensions.Logging` logger factory. From this point, log messages will reach NLog.

Application code continues using `ILogger<T>` without using any NLog specific logging API.

## 3. Configure NLog

NLog supports multiple configuration approaches:

* [NLog.config](Configuration-file) - Classic NLog configuration style.
* [appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json) - Configure NLog using JSON with environment overides.
* [Fluent Configuration API](Fluent-Configuration-API) - Configure NLog directly using C#.

This guide uses an `NLog.config` XML file as the configuration example. It is not a requirement. Create a file named `NLog.config` in the application project root directory and add the following content:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      throwConfigExceptions="true"
      autoReload="true">
  <targets async="true">
    <target xsi:type="Console" name="console" layout="${MicrosoftConsoleLayout}" />

    <target xsi:type="File" name="file" fileName="logs/app-${shortdate}.log" maxArchiveFiles="7">
      <layout xsi:type="MicrosoftConsoleJsonLayout" includeScopes="true" includeActivityIds="true" />
    </target>
  </targets>
  <rules>
    <!-- Reduce noise from .NET framework, and route relevant logging to output targets -->
    <logger name="System.*" finalMinLevel="Warning" />
    <logger name="Microsoft.*" finalMinLevel="Warning" />
    <logger name="Microsoft.Hosting.Lifetime*" finalMinLevel="Info" />
    <logger name="*" minLevel="Info" writeTo="console,file" />
  </rules>
</nlog>
```

This configuration defines:

* **Targets** — Output destinations where log messages are written. See [NLog Targets](https://nlog-project.org/config/?tab=targets)
* **Rules** — Defines routing of log messages from loggers to output targets.
* **Layout** — Defines how log messages are formatted. See [NLog Layouts](https://nlog-project.org/config/?tab=layouts)
* **Layout Renderers** — Provides additional details to include in log output. See [NLog Layout Renderers](https://nlog-project.org/config/?tab=layout-renderers)

The [[Console-target]] writes log output to the console. The [[File-target]] writes newline-delimited JSON log events that capture [structured logging](How-to-use-structured-logging) properties and provide trace correlation identifiers (`TraceId` and `SpanId`) to correlate logs with traces in distributed systems.

Ensure that the `NLog.config` file is copied to the output directory when building or publishing the application. In Visual Studio, set the `Copy to Output Directory` property to `Copy if newer`.

## 4. Start logging

The application is now using NLog as the logging provider. Existing `ILogger<T>` logging calls will be processed by NLog and written to the configured targets.

If NLog is not working as expected, see the NLog [[Logging troubleshooting]] guide to identify configuration issues.

### Using the .NET Generic Host

If the console application uses the .NET Generic Host, NLog can be registered directly with the host using `UseNLog()`.

See [NLog.Extensions.Hosting](https://www.nuget.org/packages/NLog.Extensions.Hosting) NuGet package for information about integrating NLog with the .NET Generic Host.