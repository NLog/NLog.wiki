## Installing NLog

> ASP.NET Core users should follow [Getting started with ASP.NET Core](https://github.com/NLog/NLog.Web/wiki/Getting-started-with-ASP.NET-Core-2) first.

[NLog](https://www.nuget.org/packages/NLog/) can be downloaded from NuGet.

Just install [NLog.Config package](https://www.nuget.org/packages/NLog.Config/) and this will install also [NLog](https://www.nuget.org/packages/NLog) and [NLog.Schema](https://www.nuget.org/packages/NLog.Schema) packages - this will result in a starter config and intellisense.

Use the GUI or the following command in the Package Manager Console:
```
Install-Package NLog.Config
```

That's it, you can now compile and run your application and it will be able to use NLog.

## Configure NLog Targets for output

Next step, see [Configure NLog](Configure-NLog)

## Troubleshooting
If something is not working as expected then check here:
* [Troubleshooting Configuration](Configuration-file#troubleshooting-logging)
* [Troubleshooting Logging](Logging-troubleshooting)
* [Check Internal Logging](Internal-logging)
* [[FAQ]]
* [Platform support](Platform-support)
* [External articles and tutorials](Web-resources)