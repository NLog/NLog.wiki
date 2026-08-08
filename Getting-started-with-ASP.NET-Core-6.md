NLog integrates with the built-in ASP.NET Core logging infrastructure. Application code continues to use `ILogger<T>`, while NLog handles log routing, formatting, and writing to configured targets.

This guide shows how to configure NLog for a new or existing ASP.NET Core applications.

## 1. Install NLog

Install the [NLog ASP.NET Core](https://www.nuget.org/packages/NLog.Web.AspNetCore) NuGet package:

> dotnet add package NLog.Web.AspNetCore

## 2. Register NLog Logging Provider

Update `Program.cs` to include `UseNLog()`:
```csharp
using NLog.Web;

var builder = WebApplication.CreateBuilder(args);

// Remove default Microsoft logging providers
builder.Logging.ClearProviders();
// Register NLog
builder.Host.UseNLog();

var app = builder.Build();

app.Run();
```

`UseNLog()` registers NLog as the logging provider for the ASP.NET Core host. From this point log messages will be processed by NLog.

## 3. Configure NLog
NLog supports several configuration approaches:

- [NLog.config](Configuration-file) - Classic NLog configuration style.
- [appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json) - `UseNLog()` automatically loads the  `"NLog"` section if present, with environment overrides.
- [[Fluent-Configuration-API]]  - Configure NLog directly using C# at application startup.

This guide uses an `NLog.config` XML file as the configuration example, but the alternatives above also work. Create a file named `NLog.config` in the application project root directory and add the following content:
```xml
<?xml version="1.0" encoding="utf-8" ?>
   <nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         throwConfigExceptions="true"
         autoReload="true">
   <targets async="true">
      <target xsi:type="Console" name="console" layout="${MicrosoftConsoleLayout}" />

      <target xsi:type="File" name="file" fileName="logs/app-${shortdate}.log" maxArchiveFiles="7">
         <layout xsi:type="MicrosoftConsoleJsonLayout" includeScopes="true" includeActivityIds="true">
           <state name="url" layout="${aspnet-request-url}" />
           <state name="method" layout="${aspnet-request-method}" />
           <state name="statusCode" layout="${aspnet-response-statuscode}" />
         </layout>
      </target>
   </targets>
   <rules>
       <!-- Reduce noise from ASP.NET framework, and route relevant logging to output targets -->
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

The [[Console-target]] ensures that ASP.NET Core [hosting lifetime startup messages](https://github.com/NLog/NLog.Web/wiki/Hosting-Lifetime-Startup-Messages) are available on the console. The [[file-target]] writes newline-delimited JSON log events that capture [structured logging](How-to-use-structured-logging) properties and trace context (`TraceId` and `SpanId`) for correlating logs with traces in distributed systems.

Ensure that the `NLog.config` file is copied to the output directory when building or publishing the application. In Visual Studio, set the `Copy to Output Directory` property to `Copy if newer`.

## 4. Start logging
NLog is now configured in the application. Start the application, and existing `ILogger<T>` calls will be processed by NLog and written to the configured targets.

If NLog is not working as expected, see the NLog [[Logging troubleshooting]] guide to identify configuration issues.

---
 ℹ️  See also [examples in GitHub](https://github.com/NLog/NLog.Web/tree/master/examples)
---