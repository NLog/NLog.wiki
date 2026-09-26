NLog integrates with the built-in Microsoft.Extensions.Logging (MEL) infrastructure. Application code continues to use `ILogger<T>`, while NLog handles log routing, formatting, and writing to configured targets.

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

`AddNLog()` registers NLog as the logging provider for the `Microsoft.Extensions.Logging` LoggerFactory. From this point log messages will be processed by NLog.

## 3. Configure NLog

NLog supports several configuration approaches:

* [NLog.config](Configuration-file) - Classic NLog configuration style.
* [appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json) - `AddNLog()` automatically loads the  `"NLog"` section if present, with environment overrides.
* [Fluent Configuration API](Fluent-Configuration-API) - Configure NLog directly using C#.


This guide uses an `NLog.config` XML file as the configuration example, but the alternatives above also work. Create a file named `NLog.config` in the application project root directory and add the following content:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      throwConfigExceptions="true"
      autoReload="true">
  <targets async="true">
    <hello>test</hello>
    <target xsi:type="Console" name="console" layout="${MicrosoftConsoleLayout}" />

    <target xsi:type="File" name="file" fileName="logs/app-${shortdate}.log" maxArchiveFiles="7">
      <layout>${longdate}|${level}|${message}|${all-event-properties}|${exception:format=tostring}</layout>
    </target>
  </targets>
  <rules>
    <!-- Reduce noise from .NET Core Host, and route relevant logging to output targets -->
    <logger name="System.*" finalMinLevel="Warning" />
    <logger name="Microsoft.*" finalMinLevel="Warning" />
    <logger name="Microsoft.Hosting.Lifetime*" finalMinLevel="Info" />
    <logger name="*" minLevel="Info" writeTo="console,file" />
  </rules>
</nlog>
```
This configuration includes:

- **Targets** — Define output destinations for writing log messages. See [NLog Targets](https://nlog-project.org/config/?tab=targets)
- **Rules** — Define how log messages are routed from loggers to output targets.
- **Layout** — Define how log messages are formatted. See [NLog Layouts](https://nlog-project.org/config/?tab=layouts)
- **Layout Renderers** - Provide additional details to include in log output. See [NLog Layout Renderers](https://nlog-project.org/config/?tab=layout-renderers)

The [[Console-target]] ensures that .NET Core [hosting lifetime startup messages](https://github.com/NLog/NLog.Web/wiki/Hosting-Lifetime-Startup-Messages) are available on the console. The [[file-target]] uses a simple layout, but the layout can be changed to [JSON](https://nlog-project.org/config/?tab=layouts) to capture [structured logging](How-to-use-structured-logging) properties and trace context (`TraceId` and `SpanId`) to correlate logs with traces in distributed systems.

Ensure that the `NLog.config` file is copied to the output directory when building or publishing the application. In Visual Studio, set the `Copy to Output Directory` property to `Copy if newer`.

## 4. Start logging
NLog is now configured in the application. Start the application, and existing `ILogger<T>` calls will be processed by NLog and written to the configured targets.

You are not required to use the `ILogger<T>`, if you prefer using `NLog.LogManager.GetCurrentClassLogger()` in the console application.

If NLog is not working as expected, see the NLog [[Logging troubleshooting]] guide to identify configuration issues.

### Using the .NET Generic Host

If the console application uses the .NET Generic Host, NLog can be registered directly with the host using `UseNLog()`.

See the [NLog.Extensions.Hosting](https://www.nuget.org/packages/NLog.Extensions.Hosting) NuGet package for information about integrating NLog with the .NET Generic Host.