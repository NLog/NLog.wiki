A specialized layout that renders like default Microsoft Console Logger.

> Platforms Supported: **All**

> Introduced with NLog.Extensions.Logging ver. 1.7.2

```xml
<nlog>
  <targets>
    <target name="lifetimeConsole" xsi:type="Console" layout="${MicrosoftConsoleLayout}"  />
  </targets>
  <rules>
     <logger name="Microsoft.Hosting.Lifetime" level="Info" writeTo="lifetimeConsole" final="true" /> 
  </rules>
</nlog>
```

This would write: 

```
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press CTRL-C to shut down.
```
