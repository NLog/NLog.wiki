ASP.NET Http Request [EndPoint](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.http.endpoint.metadata) MetaData [Name](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.routing.endpointnamemetadata.endpointname). The name of the logical endpoint in the application. Assigned using `WithName` or `[EndpointName]`.

> Platforms Supported: **Limited** (Only supported in [ASP.NET Core v3+](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.iendpointfeature))

> Introduced with NLog.Web.AspNetCore v6.0.3

## Configuration Syntax
```
${aspnet-request-endpoint-name}
```

## Notes

See also [${aspnet-request-endpoint-group}](AspNet-Request-EndPoint-Group-Layout-Renderer) and [${aspnet-request-endpoint}](AspNet-Request-EndPoint-Layout-Renderer)