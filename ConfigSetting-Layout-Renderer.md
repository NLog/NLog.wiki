Lookup value from the appsettings.json or appsettings.Production.json and other configuration sources/overrides.

> Introduced with [NLog.Extensions.Logging](https://www.nuget.org/packages/NLog.Extensions.Logging) 1.4.0 and [NLog.Web.AspNetCore](https://www.nuget.org/packages/nlog.web.aspnetcore) 4.8.0

## Configuration Syntax
```
${configsetting:item=String:default=String}
```

## Parameters

### Rendering Options

* **item** - Key in the config. Required. Use `.` for nested objects.
* **Default** - Default value if not present. Optional.

## Register ConfigSetting Lookup
The `${configsetting}` needs 

## Setup ConfigSetting
`${configsetting}` depends on Microsoft.Extensions.Configuration being loaded first, so if loading NLog `LoggingConfiguration` very early then `${configsetting}` will not resolve the expected values. If needing to setup NLog before calling `UseNLog()` / `AddNLog()` on the `HostBuilder`, then are these options available:

NLog Fluent Setup using `LoadConfigurationFromAppSettings()` from NLog.Web.AspNetCore-nuget-package:
```c#
var logger = LogManager.Setup()
                       .LoadConfigurationFromAppSettings()
                       .GetCurrentClassLogger();
```

NLog Fluent Setup using `LoadConfigurationFromSection(()` from NLog.Extensions.Logging-nuget-package:
```c#
IConfigurationRoot config = new ConfigurationBuilder()
    .AddJsonFile(path: "AppSettings.json").Build();
var logger = LogManager.Setup()
                       .LoadConfigurationFromSection(config)
                       .GetCurrentClassLogger();
```

NLog v4 can perform manual registration like this with NLog.Extensions.Logging:
```c#
IConfigurationRoot config = new ConfigurationBuilder()
    .AddJsonFile(path: "AppSettings.json").Build();
NLog.Extensions.Logging.ConfigSettingLayoutRenderer.DefaultConfiguration = config;
```

## Examples

Example: appsettings.json:

```json
{
    "Mode":"Prod",
    "Options":{
        "StorageConnectionString":"UseDevelopmentStorage=true",
    }
}
```

Config Setting Lookup:

```
${configsetting:item=Mode} // renders "Prod"
${configsetting:item=Options.StorageConnectionString} // renders "UseDevelopmentStorage=true"
${configsetting:item=Options.TableName:default=MyTable} // renders "MyTable"
```   

Config Setting Lookup Cached:

```
${configsetting:cached=True:item=Mode}
```

Notice `appsettings.json` gives the ability to make environment-specific overrides (Ex. `appsettings.Production.json`). See also [[Environment-specific-NLog-Logging-Configuration]]