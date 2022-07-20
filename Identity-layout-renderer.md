Thread identity information (name and authentication information). 

> Platforms Supported: **Limited** (Not supported on NetStandard1.3+1.5)

### Note .NET Core 3

Set `AppDomain.CurrentDomain.SetPrincipalPolicy(PrincipalPolicy.UnauthenticatedPrincipal)` in the Main method of your application, otherwise this renderer could render empty unexpectedly. ([Read more](https://github.com/dotnet/runtime/issues/29151))

## Configuration Syntax
```
${identity:authType=Boolean:separator=String:name=Boolean
          :isAuthenticated=Boolean}
```

## Parameters
### Rendering Options
* **authType** - Indicates whether to render Thread.CurrentPrincipal.Identity.AuthenticationType.Boolean Default: True
* **separator** - Separator to be used when concatenating parts of identity information. Default: :
* **name** - Indicates whether to render Thread.CurrentPrincipal.Identity.Name.Boolean Default: True
* **isAuthenticated** - Indicates whether to render Thread.CurrentPrincipal.Identity.IsAuthenticated.Boolean Default: True

## Notes
- [${environment-user}](Environment-User-Layout-Renderer) is an alternative that depends on [Environment.UserName](https://docs.microsoft.com/en-us/dotnet/api/system.environment.username), which is compatible with NetCore2 on both Windows/Linux (with less overhead).

- [${windows-identity}](Windows-Identity-Layout-Renderer) is an alternative that depends on [WindowsIdentity.Getcurrent()](https://docs.microsoft.com/en-us/dotnet/api/system.security.principal.windowsidentity.getcurrent)
