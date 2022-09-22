[NLog extensions](Extending-NLog) must be registered before they can be used in NLog configuration. This can be done in different ways:

## Include assembly-name in type for NLog extensions
NLog 5.0 introduces the ability to use fully qualified name when specifying the type for a config-item.

```xml
<nlog> 
  <targets> 
    <target name="mytarget" type="CustomTarget, MyAssemblyName" />
  </targets> 
```

## Register NLog extensions from assembly in NLog config

Include your assembly with the `<extensions>` syntax. Use the assembly name (not the filename)

```xml
<nlog> 
  <extensions> 
    <add assembly="MyAssemblyName"/> 
  </extensions> 
```

## Register NLog extensions from assembly at runtime
Provide the name of the assembly, which contains the NLog extension types:

```c#
NLog.LogManager.Setup().SetupExtensions(s => s.RegisterAssembly("MyAssemblyName"));
```

## Register NLog extensions from delegate at runtime

Register manually your extension. Do this before loading the NLog config (Creating the first Logger-object), so in the beginning of e.g. `main()`, or `app_start`.

### LogFactory SetupExtensions
NLog 4.7 introduces a new method `LogManager.Setup()`, that allows fluent configuration of the LogFactory options. This will be a common place for all settings, instead of static methods on the different NLog types.

To register a custom LayoutRenderer:

```c#
NLog.LogManager.Setup().SetupExtensions(s =>
   s.RegisterLayoutRenderer("trace_id", (logevent) => CorrelationIdentifier.TraceId.ToString())
);
```

To register a custom Target:

```c#
NLog.LogManager.Setup().SetupExtensions(s =>
   s.RegisterTarget<MyNamespace.MyFirstTarget>("MyFirst")
);
```

### Short syntax
Short syntax introduced in NLog 4.4
```c#
//target
Target.Register<MyNamespace.MyFirstTarget>("MyFirst"); //generic
Target.Register("MyFirst", typeof(MyNamespace.MyFirstTarget)); //OR, dynamic

//layout renderer
LayoutRenderer.Register<MyNamespace.MyFirstLayoutRenderer>("MyFirst"); //generic
LayoutRenderer.Register("MyFirst", typeof(MyNamespace.MyFirstLayoutRenderer)); //dynamic

//layout
Layout.Register<MyNamespace.CsvLayout>("csv"); //generic
Layout.Register("csv", typeof(MyNamespace.CsvLayout)); //dynamic
```

### Older syntax
Older syntax, still supported

```c#
//target
ConfigurationItemFactory.Default.Targets
                            .RegisterDefinition("MyFirst", typeof(MyNamespace.MyFirstTarget));

//layout renderer
ConfigurationItemFactory.Default.LayoutRenderers
                            .RegisterDefinition("hello-world", typeof(MyNamespace.HelloWorldLayoutRenderer));

//layout 
ConfigurationItemFactory.Default.Layouts
                            .RegisterDefinition("csv", typeof(MyNamespace.CsvLayout));


```

## Automatic loading NLog extensions from assemblies with NLog prefix
⚠️ NLog 5.0 no longer automatically scans all assemblies to register NLog extensions. This avoids an overhead during startup, and because it doesn't work with `<packagereference>`. To explicit enable the automatic scanning, then one can specify `autoLoadAssemblies="true"` in `<nlog>`.

Introduced in NLog 4.0, where it automatically scans all assemblies starting with "NLog", and attempt to register any available NLog extensions types.

Name your assembly "NLog*.dll", like “NLog.CustomTarget.dll”. When the assembly is in the same folder as nlog.dll, it will be autoloaded when the configuration changes. You could hot-swap those NLog extensions. 