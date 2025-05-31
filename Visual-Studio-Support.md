NLog integrates with Visual Studio®

## Intellisense

NLog supports Intellisense when editing XML configuration files. Install the [NLog.Schema](https://www.nuget.org/packages/NLog.Schema/)-nuget-package and update the `NLog.config`-file:
```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd NLog.xsd">
  <!-- configuration goes here --> 
</nlog>
```

Alternative enable "Automatically download DTDs and schemas" (Visual Studio Options), then Intellisense works with using direct URL:

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd http://www.nlog-project.org/schemas/NLog.xsd">
  <!-- configuration goes here --> 
</nlog>
```

Notice Intellisense will only work in Visual Studio when using `xsi:type="..."`:
```xml
<target xsi:type="TypeName"/>
```
And not:
```xml
<target type="TypeName"/>
```

## Legacy

### Integration with Add/Reference dialog
NLog Setup registers the appropriate AssemblyFolders entry in registry so that Visual Studio is able to locate the *.dll files and present them in Add Reference dialog. This is supported in all Visual Studio versions.


### New Item Templates
NLog comes with 3 sample configuration files that can be quickly added to you project through Add New Item dialog. They are:
* configuration file that defines one File Target (typical)
* configuration file that defines one Console Target
* empty configuration file

Please note that you need to change “Copy To Output Directory” option of properties of NLog.config to “Copy Always”


Note that “New Item” templates are supported on Visual Studio 2005 and higher (including Express Editions).

### Code Snippets
NLog installs a Visual Studio 2005 Code Snippet called “nlogger” that can be used to quickly declare a logger instance. It inserts the following piece of text:
```csharp
private static Logger logger = LogManager.GetCurrentClassLogger();
```