 ℹ️  See also [Environment specific NLog Logging Configuration](Environment-specific-NLog-Logging-Configuration)

## Loading NLog configuration from file
NLog will automatically [scan for configuration files](https://github.com/NLog/NLog/wiki/Configuration-file#file-locations), but sometimes the platform requires explicit configuration loading like this:

```c#
NLog.LogManager.Configuration = new NLog.Config.XmlLoggingConfiguration("nlog.config");
```

## Loading NLog configuration from string
The configuration can also come from standard string like this with NLog v4.6:

```c#
NLog.LogManager.Configuration = NLog.Config.XmlLoggingConfiguration.CreateFromXmlString(xmlString);
```

NLog v5 introduces this fluent extension-method:
```c#
NLog.LogManager.Setup().LoadConfigurationFromXml(xmlString);
```

## Loading NLog config from Assembly Resource
You need to put the NLog.config file into the application-project, then edit file's properties - change the **build action** to **embedded resource**.

```c#
public static Stream GetEmbeddedResourceStream(Assembly assembly, string resourceFileName)
{
  var resourcePaths = assembly.GetManifestResourceNames()
    .Where(x => x.EndsWith(resourceFileName, StringComparison.OrdinalIgnoreCase))
    .ToList();
  if (resourcePaths.Count == 1)
  {
    return assembly.GetManifestResourceStream(resourcePaths.Single());
  }
  return null;
}

var nlogConfigStream = GetEmbeddedResourceStream(myAssembly, "NLog.config");
if (nlogConfigStream != null)
{
    var xmlString = new System.IO.StreamReader(nlogConfigStream).ReadToEnd();
    NLog.LogManager.Configuration = NLog.Config.XmlLoggingConfiguration.CreateFromXmlString(xmlString);
}
```

NLog v5 introduces this [fluent configuration](https://github.com/NLog/NLog/wiki/Fluent-Configuration-API) extension-method:

```c#
NLog.LogManager.Setup().LoadConfigurationFromAssemblyResource(typeof(App).GetTypeInfo().Assembly);
```

## Xamarin Android
**⚠️ NLog v5 will no longer scan the `assets` folder for `NLog.config`. Instead consider using Embedded Assembly Resource**

With NLog v4 then the NLog.dll built for Xamarin Android would automatically scan the `assets` folder for `NLog.config`.

If the file name is different, then NLog v4 also supported this:

```c#
LogManager.Configuration = new XmlLoggingConfiguration("assets/someothername.config");
````

If using the NLog.dll built for NetStandard in Xamarin, then the Android `assets`-folder is not recognized or scanned. Instead consider using Assembly Resource.

To explicly read file from [Android Assets](https://learn.microsoft.com/en-us/xamarin/android/app-fundamentals/resources-in-android/android-assets), then one can do this:
```c#
AssetManager assets = this.Assets;
var assetStream = assets.Open("NLog.config");
var xmlString = new System.IO.StreamReader(assetStream).ReadToEnd();
NLog.LogManager.Configuration = NLog.Config.XmlLoggingConfiguration.CreateFromXmlString(xmlString);
```