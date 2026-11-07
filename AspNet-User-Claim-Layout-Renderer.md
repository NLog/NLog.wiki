ASP.NET [User Claims](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/claims) authorization values.

> Platforms Supported: **All**

> Introduced with NLog.Web.AspNetCore v4.10.0, and with NLog.Web v5.1.0 for NET46

## Configuration Syntax
```
${aspnet-user-claim:ClaimTypes.Name}
```

### Parameters

*ClaimType* - default parameter. Key to lookup using `ClaimsIdentity.FindFirst(string)` with fallback to `ClaimsPrincipal.FindFirst(string)`. When value is prefixed with `ClaimTypes.` (Remember dot) then it will lookup in well-known claim types from [ClaimTypes](https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimtypes)-constants. For example `ClaimsTypes.Name`
 > NLog.Web.AspNetCore v5.3.3 supports outputting all values, when not having specified any ClaimType.

### Formatting options
NLog.Web.AspNetCore v5.3.3 supports the following formatting options, when outputting all value by not specifying any ClaimType:

* **outputFormat** - Renders as flat string or as JSON. Default: `Flat`.
  - `Flat` - Key-value-pair as standard string
  - `JsonArray` - Key-value-pair in JSON-array
  - `JsonDictionary` - Key-value-pair as JSON-dictionary
* **itemSeparator** - Separator between items. Default: `,`. Only applies when OutputFormat is `Flat`.
* **valueSeparator** - Separator between value and key. Default: `=`. Only applies when OutputFormat is `Flat`. 
* **ValuesOnly** - Only render the values of the key/value pairs. Default: `false`.
* **LowerCaseKeys** - Convert Keys to lowercase. Default: `false`.

## Remarks
See also [ClaimTypes](https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimtypes)-constants.

For [Azure Entra Access Tokens](https://learn.microsoft.com/entra/identity-platform/access-tokens) then one can resolve the following [Entra Claim-values](https://learn.microsoft.com/entra/identity-platform/optional-claims-reference):

- `${aspnet-user-claim:oid}` - Azure AccessToken ObjectId
- `${aspnet-user-claim:tid}` - Azure AccessToken TenantId
- `${aspnet-user-claim:appid}` - Azure AccessToken ApplicationId