ASP.NET Http Request [Connection Id](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.connectioninfo.id). The unique identifier that represents the connection.

> Platforms Supported: **All**

> Introduced with NLog.Web.AspNetCore v5.0.1

## Configuration Syntax
```
${aspnet-tls-handshake:property=Protocol}
```

### Property Enum
- CipherAlgorithm - Gets the [CipherAlgorithmType](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.cipheralgorithmtype).
- CipherStrength - Gets the cipher strength.
- HashAlgorithm - Gets the [HashAlgorithmType](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.hashalgorithmtype).
- HashStrength - Gets the hash strength.
- KeyExchangeAlgorithm - Gets the [ExchangeAlgorithmType](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.exchangealgorithmtype).
- KeyExchangeStrength - Gets the key exchange algorithm strength.
- Protocol - Gets the [SslProtocols](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.sslprotocols).

See also [ITlsHandshakeFeature](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.connections.features.itlshandshakefeature)