The NLog Fluent Configuration API allows you to configure NLog directly in C# instead of XML.

- No XML required. No separate configuration file required.
- Explicit setup logging as part of application startup
- Compile-time checking
- Full access to NLog features
- Allow building reusable components or libraries with addtional [NLog extensions](Extending-NLog).

The NLog LogFactory has support for fluent setup of the initial NLog configuration:
- `LoadConfiguration` - Explicit build/adjust NLog config. Introduced with NLog 4.7 but heavily improved with NLog 5.0
- `SetupExtensions` - Registration of NLog extensions before loading configuration. Introduced with NLog 4.7
- `SetupSerialization` - Override default log output for specific object types. Introduced with NLog 4.7
- `SetupLogFactory` - LogFactory specific options. Introduced with NLog 5.0
- `SetupInternalLogger` - InternalLogger specific options. Introduced with NLog 4.7
- `LoadConfigurationFromFile` - For loading NLog config from specific xml file. Introduced with NLog 4.7
- `LoadConfigurationFromXml` - For loading NLog config from xml content. Introduced with NLog 4.7

### Example with LoadConfiguration

Build NLog config that writes everything to console:
```c#
NLog.LogManager.Setup().LoadConfiguration(builder => {
   builder.ForLogger().WriteToConsole()
});
```

Build NLog config that writes to file and console:
```c#
NLog.LogManager.Setup().LoadConfiguration(builder => {
   builder.ForLogger().FilterMinLevel(LogLevel.Info).WriteToConsole();
   builder.ForLogger().FilterMinLevel(LogLevel.Debug).WriteToFile(fileName: "App_${shortdate}.txt");
});
```

Build NLog config that writes to custom target::
```c#
NLog.LogManager.Setup().LoadConfiguration(builder => {
   builder.ForLogger().FilterMinLevel(LogLevel.Info).WriteTo(new MyCustomTarget() { Layout = "${message}" });
});
```

Build NLog config that restricts output from noisy logger:
```c#
NLog.LogManager.Setup().LoadConfiguration(builder => {
   builder.ForLogger("Microsoft.*").WriteToNil(finalMinLevel: LogLevel.Warn);
   builder.ForLogger().FilterMinLevel(LogLevel.Info).WriteToConsole();
});
```

### Example with SetupExtensions
To register a custom LayoutRenderer:
```c#
NLog.LogManager.Setup().SetupExtensions(ext =>
   ext.RegisterLayoutRenderer("trace_id", (logevent) => CorrelationIdentifier.TraceId.ToString())
);
```
To register a custom Target:
```c#
NLog.LogManager.Setup().SetupExtensions(ext =>
   ext.RegisterTarget<MyNamespace.MyFirstTarget>("MyFirst")
);
```

### Example with SetupSerialization
Override the default object reflection for `System.Net.WebException`:
```c#
NLog.LogManager.Setup().SetupSerialization(s =>
   s.RegisterObjectTransformation<System.Net.WebException>(ex => new {
      Type = ex.GetType().ToString(),
      Message = ex.Message,
      StackTrace = ex.StackTrace,
      Source = ex.Source,
      InnerException = ex.InnerException,
      Status = ex.Status,
      Response = ex.Response.ToString(),  // Call your custom method to render stream as string
   })
);
```
Skip default object reflection for `ReadOnlyMemory<byte>`:
```c#
NLog.LogManager.Setup().SetupSerialization(s =>
   s.RegisterObjectTransformation<ReadOnlyMemory<byte>>(obj => obj.Length)
);
```

## Examples with SetupLogFactory
Explicit configure the global NLog TimeSource:
```c#
NLog.LogManager.Setup().SetupLogFactory(fac =>
   fac.SetTimeSourcAccurateUtc()
);
```
Explicit activate exceptions on configuration errors:
```c#
NLog.LogManager.Setup().SetupLogFactory(fac =>
   fac.SetThrowConfigExceptions(true)
);
```
Explicit configure the global LogLevel threshold:
```c#
NLog.LogManager.Setup().SetupLogFactory(fac =>
   fac.SetGlobalThreshold(LogLevel.Info)
);
```

### Example with SetupInternalLogger
Write internal warnings and errors to console output:
```c#
NLog.LogManager.Setup().SetupExtensions(intern =>
   intern.SetMinimumLogLevel(LogLevel.Warn).LogToConsole(true)
);
```
Register event handler to be called on warnings and errors:
```c#
NLog.LogManager.Setup().SetupExtensions(intern =>
   intern.SetMinimumLogLevel(LogLevel.Warn).AddLogSubscription((sender, evt) => ReportEvent(evt.Message))
);
```

### Example with LoadConfigurationFromAppSettings
Loads NLog config from appsettings.json (with fallback to NLog.confg) and requires [NLog.Web.AspNetCore](https://www.nuget.org/packages/NLog.Web.AspNetCore):

```c#
var logger = LogManager.Setup()
                       .LoadConfigurationFromAppSettings()
                       .GetCurrentClassLogger();
```

See also [NLog configuration with appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json)

### Example with LoadConfigurationFromSection
Loads NLog config from Microsoft Configuration Section, and requires [NLog.Extensions.Logging](https://www.nuget.org/packages/NLog.Extensions.Logging):

```c#
var config = new ConfigurationBuilder()
                .SetBasePath(basePath ?? Directory.GetCurrentDirectory())
                .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
                .AddJsonFile($"appsettings.{environment}.json", optional: true)
                .AddEnvironmentVariables().Build();
var logger = LogManager.Setup()
                       .LoadConfigurationFromSection(config)
                       .GetCurrentClassLogger();
```

See also [NLog configuration with appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json)

### Example with LoadConfigurationFromFile
Ensure NLog config has been loaded, and fail with exception when not:
```c#
NLog.LogManager.Setup().LoadConfigurationFromFile(optional: false);
```

### Example with LoadConfigurationFromXml
Load NLog config from custom location (like assembly resource):
```c#
var fileXmlContent = File.ReadAllText(xmlFilePath);
NLog.LogManager.Setup().LoadConfigurationFromXml(fileXmlContent);
```