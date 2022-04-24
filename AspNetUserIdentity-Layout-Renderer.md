ASP.NET HttpContext User.Identity.Name

> Platforms Supported: **All** 

Similar the `AUTH_USER` / `REMOTE_USER` / `LOGON_USER` in Server Variables.

## Configuration Syntax
```
${aspnet-user-identity}
```

### ASP.NET Core Details
Adding Identity in ASP.NET Core 2.2 using `IServiceCollection` in `ConfigureServices`:

```c#
services.AddIdentity<IdentityUser, IdentityRole>()
    .AddRoles<IdentityRole>()
    .AddDefaultTokenProviders()
    .AddDefaultUI();
```

See also [Introduction to Identity on ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity) (Configuring `IdentityOptions`)