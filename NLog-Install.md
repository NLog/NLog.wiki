## Installing NLog

> ASP.NET Core users should follow [Getting started with ASP.NET Core](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-2) first.

**Standard install**

1. Install the latest [NLog](https://www.nuget.org/packages/NLog/) from NuGet.
2. Setup initial `NLog.config` xml-file
   - Example [NLog.config](https://raw.githubusercontent.com/NLog/NLog/dev/src/NuGet/NLog.Config/content/NLog.config) can be downloaded and just added to your main application project.
   - Set "Copy To Output Directory" to "Copy if newer" for the `NLog.config`.

That's it, you can now compile and run your application and it will be able to use NLog.

## Tutorial

Next step, see [Tutorial](Tutorial)

## Troubleshooting
If something is not working as expected then check here:
* [Troubleshooting Configuration](Configuration-file#troubleshooting-logging)
* [Troubleshooting Logging](Logging-troubleshooting)
* [Check Internal Logging](Internal-logging)
* [[FAQ]]
* [Platform support](Platform-support)
* [External articles and tutorials](Web-resources)