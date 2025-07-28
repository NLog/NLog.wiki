ASP.NET Http Request [EndPoint](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.http.endpoint.metadata) MetaData [Group-Name](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.routing.endpointgroupnameattribute.endpointgroupname). The group name of the logical endpoint in the application. Assigned using `WithGroupName` or `[EndpointGroupName]`.

> Platforms Supported: **Limited** (Only supported in [ASP.NET Core v3+](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.features.iendpointfeature))

> Introduced with NLog.Web.AspNetCore v6.0.3

## Configuration Syntax
```
${aspnet-request-endpoint-group}
```

## Notes

See also [${aspnet-request-endpoint}](AspNet-Request-EndPoint-Layout-Renderer) and [${aspnet-request-endpoint-name}](AspNet-Request-EndPoint-Name-Layout-Renderer)