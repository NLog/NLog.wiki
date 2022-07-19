ASP.NET [User Claims](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/claims) authorization values.

> Platforms Supported: **Limited** (Only supported in ASP.NET Core)

> Introduced with NLog.Web.AspNetCore v4.10.0, and with NLog.Web v5.1.0 for NET46

## Configuration Syntax
```
${aspnet-user-claim:ClaimTypes.Name}
```

### Parameters

*ClaimType* - default parameter. Key to lookup using `ClaimsIdentity.FindFirst(string)` with fallback to `ClaimsPrincipal.FindFirst(string)`. When value is prefixed with `ClaimTypes.` (Remember dot) then it will lookup in well-known claim types from [ClaimTypes](https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimtypes)-constants. For example `ClaimsTypes.Name`

## Remarks
See also [ClaimTypes](https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimtypes)-constants.