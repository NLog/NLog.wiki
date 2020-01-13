The local IP address whether IPv4 or IPv6 from [NetworkInterface.GetAllNetworkInterfaces](https://docs.microsoft.com/en-us/dotnet/api/system.net.networkinformation.networkinterface.getallnetworkinterfaces)

> Platforms Supported: **Limited** (Not supported on NetStandard1.3+1.5)

> Introduced with NLog 4.6.8

## Configuration Syntax
```
${local-ip:addressFamily=InterNetwork}
```

## Parameters

* **AddressFamily** - Explicitly prioritize IP addresses from a certain [AddressFamily](https://docs.microsoft.com/en-us/dotnet/api/system.net.sockets.addressfamily) (Ex. InterNetwork / InterNetworkV6)

### Improving Performance

The lookup of the active IP-address on the local machine has a performance hit. For better performance then it is recommended to use it with [cachedSeconds](https://github.com/nlog/NLog/wiki/Cached-Layout-Renderer) like this:

```
${local-ip:cachedSeconds=60}
```
