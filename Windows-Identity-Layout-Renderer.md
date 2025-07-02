Render Windows identity information (username) from the current thread-context.

> Platforms Supported: **Limited** - Windows only and requires nuget-package [NLog.WindowsIdentity](https://www.nuget.org/packages/NLog.WindowsIdentity/) since NLog 5.0

## Configuration Syntax
```
${windows-identity:userName=Boolean:domain=Boolean}
```

## Parameters
### Rendering Options
* **userName** - Indicates whether username should be included. Boolean Default: True
* **domain** - Indicates whether domain name should be included. Boolean Default: True

## Notes
- [${environment-user}](Environment-User-Layout-Renderer) is an alternative that depends on [Environment.UserName](https://docs.microsoft.com/en-us/dotnet/api/system.environment.username), which is compatible with both Windows/Linux (and less overhead).

- [${identity}](Identity-layout-renderer) is an alternative that depends on [Thread.CurrentPrincipal](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread.currentprincipal).

- [${aspnet-user-identity}](AspNetUserIdentity-layout-renderer) is an alternative that only works on ASP.NET Applications with identity enabled.