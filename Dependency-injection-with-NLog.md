NLog allows one to override the default method for creating new objects when loading configuration from `NLog.config`.

```C#
NLog.Config.ConfigurationItemFactory.Default.CreateInstance
```

NLog will only be able to create objects of known types. To support custom objects one must also register the config-item-type before it will be recognized. See also [[Register your custom component]]

NLog will by default use the default constructor for creating new objects. But one can override the creation like this:

```C#
var defaultConstructor = NLog.Config.ConfigurationItemFactory.Default.CreateInstance;
NLog.Config.ConfigurationItemFactory.Default.CreateInstance.CreateInstance = type =>
{
   if (type == typeof(MyCustomTarget))
       return new MyCustomTarget(myCustomParameter);
   
   return defaultConstructor(type);
};
```

## Initialize NLog configuration with Dependency Injection Provider
The combination of dynamic logging configuration and dependency injection can give a catch22. You want to have logging up and running early, but this will fail if dependent on custom objects that requires a dependency injection provider is fully loaded.

The "ugly" work-around to this catch22 is to have two constructors for your custom-objects:
- Default Constructor that initializes an object in disabled state (Ignored by dependency injection provider).
- Specialized Constructor that initializes an object in working state.

Alternative override the `CreateInstance`-method as first thing (Before creating first Logger-object or loading NLog config). Where it calls the specialized constructor with parameters that signals that it should be in disabled state.

Then one can "just" perform a reload of the NLog config, after the dependency injection provider has been fully loaded and performed final override of `CreateInstance`. This will make NLog recreate all configuration items once again, and now with a working dependency injection provider that calls the specialized constructor with correct parameters.

```c#
NLog.LogManager.Configuration = NLog.LogManager.Configuration.Reload();
```

## Initialize NLog configuration after runtime changes
The combination of dynamic logging configuration and NLog-targets that only applies configuration during initialization can give a catch22. You want to have logging up and running early, but this will fail if NLog-targets initialization depends on configuration settings being available. This can lead to NLog-targets failing to initialize so NLog suddenly is disabled, or NLog-targets never using the configured destination.

#### GDC and whenEmpty
The recommended solution to this problem is to make use of [GDC](https://github.com/NLog/NLog/wiki/Gdc-layout-renderer) and [whenEmpty](https://github.com/NLog/NLog/wiki/WhenEmpty-Layout-Renderer):

```xml
<target xsi:type="ElasticSearch" uri="${gdc:item=targetUri:whenEmpty=http\://localhost}">
```

Then one can apply the dynamic configuration change like this:
```c#
NLog.GlobalDiagnosticsContext.Set("targetUri", "http://127.0.0.1/");
NLog.LogManager.Configuration = NLog.LogManager.Configuration.Reload();
```

Please note that `Configuration.Reload()` will cause all NLog-variables to be reset. This is why GDC is being used to store the dynamic configuration.

### Re-initialize single target
The standard NLog targets supports reinitialization, but it is not always supported by 3rdParty NLog targets. This can happen if closing NLog-target performs dispose of members, that are only initialized in the constructor of the NLog-target.

```c#
var target = NLog.LogManager.Configuration.FindTargetByName<BlobStorageTarget>("blob");
target?.Dispose();   // Closes the target so it is uninitialized
NLog.LogManager.ReconfigExistingLoggers(); // Ensures all targets are initialized
```

Knowing the name of the NLog-target can sometimes be a challenge, especially if the NLog-target is wrapped using [AsyncWrapper](https://github.com/nlog/NLog/wiki/AsyncWrapper-target) or [BufferingWrapper](https://github.com/nlog/NLog/wiki/BufferingWrapper-target). One can also do this:

```c#
NLog.LogManager.Configuration.AllTargets.OfType<BlobStorageTarget>().ToList().ForEach(t => t.Dispose());
NLog.LogManager.ReconfigExistingLoggers(); // Ensures all targets are initialized
```

### Re-initialize all targets
This is the big hammer, and might not be supported by all NLog-targets. This can happen if closing NLog-target performs dispose of members, that are only initialized in the constructor of the NLog-target.

```c#
NLog.LogManager.Configuration = NLog.LogManager.Configuration;
```