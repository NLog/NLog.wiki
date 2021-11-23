The NLog LogFactory has support for fluent setup of the NLog configuration.

- `SetupLogFactory` - LogFactory specific options. Introduced with NLog 5.0
- `SetupExtensions` - Registration of NLog extensions before loading configuration. Introduced with NLog 4.7
- `SetupInternalLogger` - InternalLogger specific options. Introduced with NLog 4.7
- `SetupSerialization` - Override default log output for specific object types. Introduced with NLog 4.7
- `LoadConfigurationFromFile` - Explicit load NLog config from xml file. Introduced with NLog 4.7
- `LoadConfigurationFromXml` - Explicit load NLog config from xml content. Introduced with NLog 4.7
- `LoadConfiguration` - Explicit build/adjust NLog config. Introduced with NLog 4.7 but heavily improved with NLog 5.0

## Examples with SetupLogFactory
Explicit configure the global NLog TimeSource:
```c#
NLog.LogManager.Setup().SetupLogFactory(fac => fac.SetTimeSourcAccurateUtc());
```

### Example with SetupExtensions
To register a custom LayoutRenderer:
```c#
NLog.LogManager.Setup().SetupExtensions(ext =>
   ext.RegisterLayoutRenderer("trace_id", (logevent) => CorrelationIdentifier.TraceId.ToString())
);
To register a custom Target:

NLog.LogManager.Setup().SetupExtensions(ext =>
   ext.RegisterTarget<MyNamespace.MyFirstTarget>("MyFirst")
);


