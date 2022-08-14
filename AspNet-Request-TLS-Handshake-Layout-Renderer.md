ASP.NET TLS Handshake Features [ITlsHandshakeFeature](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.connections.features.itlshandshakefeature) of the connection.

> Platforms Supported: **Limited** (Only supported in [ASP.NET Core](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.connections.features.itlshandshakefeature))

> Introduced with NLog.Web.AspNetCore v5.1.0

## Configuration Syntax
```
${aspnet-request-tls-handshake:property=Protocol}
```

### Property Enum
- CipherAlgorithm - Gets the [CipherAlgorithmType](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.cipheralgorithmtype).
- CipherStrength - Gets the cipher strength.
- HashAlgorithm - Gets the [HashAlgorithmType](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.hashalgorithmtype).
- HashStrength - Gets the hash strength.
- KeyExchangeAlgorithm - Gets the [ExchangeAlgorithmType](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.exchangealgorithmtype).
- KeyExchangeStrength - Gets the key exchange algorithm strength.
- Protocol - Gets the [SslProtocols](https://docs.microsoft.com/en-us/dotnet/api/system.security.authentication.sslprotocols).