Sends log messages to a NLog Receiver Service (using WCF or Web Services).

> Platforms Supported: **All** - Requires nuget-package [NLog.Wcf](https://www.nuget.org/packages/NLog.Wcf/) since NLog 5.0

## Configuration Syntax
```xml
<targets>
  <target xsi:type="LogReceiverService"
          name="String"
          endpointConfigurationName="String"
          endpointAddress="String"
          useBinaryEncoding="Boolean"
          clientId="Layout"
          includeEventProperties="Boolean">
    <parameter layout="Layout" name="String" type="System.Type"/><!-- repeated -->
  </target>
</targets>
```
Read more about using the [Configuration File](Configuration-file).

Note it is recommended to also apply [[BufferingWrapper-target]] with a FlushTimeout of 200ms (or higher), as LogReceiverService-target will by default create/open new connection for each batch of LogEvents.

## Parameters
### General Options
* **name** - Name of the target.

### Connection Options
* **endpointAddress** - Endpoint address. Required.

* **endpointConfigurationName** - Name of the endpoint configuration in WCF configuration file
  > Only supported on .NET Framework platform with `app.config`. Trying to enable on .NET Core fails with:
  > System.PlatformNotSupportedException: Configuration files are not supported.

### Payload Options
* **useBinaryEncoding** - Indicates whether to use binary message encoding. [Boolean](Data-types)  

* **parameters** - The list of parameters. [Collection](Data-types)  
Each collection item is represented by \<parameter /> element with the following attributes:
  * _layout_ - Layout that should be use to calculate the value for the parameter. [Layout](Data-types) Required.
  * _name_ - Name of the parameter.
  * _type_ - Type of the parameter.System.Type

* **clientId** - Application Client Identifier, translates into `NLogEvents.ClientName` [Layout](Data-types)

* **includeEventProperties** - Indicates whether to include per-event properties in the payload sent to the server. [Boolean](Data-types)

## Examples
### Passing Parameters
Parameters are passed to the WCF LogReceiverService target using one or more configuration lines such as:
```xml
<parameter name="MyParameter" layout="My Value!" />
<parameter name="nlogdir" layout="${nlogdir}" />
```
These parameters are passed over the network to the service and can be accessed by emitting events from your receiver application.

### Application for receiving events
```csharp
namespace MyLogReceiverApp
{
   using System;
   using NLog;
   using NLog.LogReceiverService;

   /// <summary>
   /// Log service server object that logs messages.
   /// </summary>
   public class LogReceiverServer : ILogReceiverServer
   {
       public void ProcessLogMessages(NLogEvents nevents)
       {
           var events = nevents.ToEventInfo("Client.");
           Console.WriteLine("in: {0} {1}", nevents.Events.Length, events.Count);

           foreach (var ev in events)
           {
               var logger = LogManager.GetLogger(ev.LoggerName);
               logger.Log(ev);
           }
       }
   }
}
```