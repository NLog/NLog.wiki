# NLogTraceListener
Captures output from System Diagnostics Trace and redirects to NLog Targets.

## Example config
Needed in your config:

```xml
  <system.diagnostics>
    <sources>
      <source name="System.ServiceModel.MessageLogging" switchValue="All">
        <listeners>
          <add name="nlog" />
        </listeners>
      </source>
    </sources>
    <sharedListeners>
      <add name="nlog" type="NLog.NLogTraceListener, NLog"  />
    </sharedListeners>
  </system.diagnostics>
```

and
```xml
  <system.serviceModel>

    <diagnostics>
        <messageLogging logEntireMessage="true"
                        logMalformedMessages="true"
                        logMessagesAtServiceLevel="true"
                        logMessagesAtTransportLevel="true"
                        />
    </diagnostics>
    
  </system.serviceModel>
```

## Performance Optimizations
**NLogTraceListener** is threadsafe and supports multithreading. To improve concurrency then ensure [useGlobalLock](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.usegloballock) is false (Default = true). See also [LowLevelDesign.org - Case of deadlock](https://lowleveldesign.org/2015/04/30/a-case-of-a-deadlock-in-a-net-application/)

**NLogTraceListener** does not need help with flushing, since this is handled automatically by the NLog engine. To improve performance then ensure [autoflush](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.autoflush) is false (Default = false).

```xml
  <system.diagnostics>
    <trace useGlobalLock="false" />
    <trace autoflush="false" />
  </system.diagnostics>
```