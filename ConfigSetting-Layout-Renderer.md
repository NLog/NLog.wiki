Value from the appsettings.json or other configuration in .NET Core

> Introduced with NLog.Extensions.Logging 1.4.0 and NLog.Web.AspNetCore 4.8.0

## Register Configuration
When calling `UseNLog()` from `NLog.Web.AspNetCore` or `NLog.Extensions.Hosting` then it will automatically register hosting environment configuration with `ConfigSettingLayoutRenderer`.

To manual register the Microsoft Extension `IConfiguration` with `${configsetting}`:

```c#
IConfigurationRoot config = new ConfigurationBuilder()
    .AddJsonFile(path: "AppSettings.json").Build();
NLog.Extensions.Logging.ConfigSettingLayoutRenderer.DefaultConfiguration = config;
```

[NLog.Web.AspNetCore](https://www.nuget.org/packages/NLog.Web.AspNetCore/) makes it easier to load `appsettings.json` (Since ver. 4.9.3):

```c#
var logger = LogManager.Setup()
                       .LoadConfigurationFromAppSettings()  // Loads appsetting.json and enables ${configsetting}
                       .GetCurrentClassLogger();
```

## Configuration Syntax
```
${configsetting:item=String:default=String}
```

## Parameters

### Rendering Options

* **item** - Key in the config. Required. Use `.` for nested objects.
* **Default** - Default value if not present. Optional.

## Example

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