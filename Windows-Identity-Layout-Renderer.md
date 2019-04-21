Thread Windows identity information (username). 

> Platforms Supported: **Limited** (Not supported on Silverlight. NetStandard must install [NLog.WindowsIdentity](https://www.nuget.org/packages/NLog.WindowsIdentity/))

## Configuration Syntax
```
${windows-identity:userName=Boolean:domain=Boolean}
```

## Parameters
### Rendering Options
* **userName** - Indicates whether username should be included. Boolean Default: True
* **domain** - Indicates whether domain name should be included. Boolean Default: True