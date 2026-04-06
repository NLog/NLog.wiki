Sends log messages to the remote instance of Log4J XML Viewer.

> Platforms Supported: **All** - Requires nuget-package [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network) since NLog v6

⚠️ This target uses an non-standard Log4J-format that includes special NLog-schema-values (_IncludeNLogData=true_). For correct Log4J-xml-format, then use [[Chainsaw-Target]]

⚠️ This target is not related to the different WPF-Controls like [dojo90 NLogViewer](https://github.com/dojo90/NLogViewer) or [erizet NlogViewer](https://github.com/erizet/NlogViewer).

This target inherits from the [Network Target](Network-target), and so it has also all the properties of the Network Target available. Using the [[Log4JXmlEventLayout]] to produce Log4J XML output.

 ℹ️ NLog v6 has merged NLogViewer-Target and ChainSaw-Target into [Log4JXml-Target](https://github.com/NLog/NLog/wiki/Log4JXml-target)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="NLogViewer"
          name="String"
          address="Layout"
          newLine="Boolean"
          onOverflow="Enum"
          maxMessageSize="Integer"
          encoding="Encoding"
          connectionCacheSize="Integer"
          lineEnding="CRLF|LF|CR|None"
          maxConnections="Integer"
          maxQueueSize="Integer"
          keepConnection="Boolean"
          onConnectionOverflow="Enum"
          includeSourceInfo="Boolean"
          includeCallSite="Boolean"
          appInfo="String"
          ndcItemSeparator="String"
          includeNdc="Boolean"
          includeNLogData="Boolean">
    <parameter layout="Layout" name="String"/><!-- repeated -->
  </target>
</targets>
```
Read more about using the [Configuration File](Configuration-file).

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Instance of Log4JXmlEventLayout that is used to format log messages. [Layout](Data-types) Default: [[Log4JXmlEventLayout]]

* **encoding** - Encoding to be used. [Encoding](Data-types) Default: utf-8

* **newLine** - Indicates whether to append newline at the end of log message. [Boolean](Data-types) Default: False

* **lineEnding** - Line Ending to be used if _newLine_ is set to true. `LineEndingMode` Default: `CRLF`. Not used if _newLine_ is `false`. Introduced in 4.3.8.
Possible values:
  * _CRLF_ - Carriage Return and Line Feed (ASCII 13, ASCII 10). (default)
  * _CR_ - Carriage Return (ASCII 13).
  * _LF_ - Line Feed (ASCII 10).
  * _NULL_ - Null terminator (ASCII 0)
  * None - No end of line characters.

* **maxMessageSize** - Maximum message size in bytes. [Integer](Data-types) Default: 65000

* **onOverflow** - Action that should be taken if the message-size is larger than _maxMessageSize_.
Possible values:
  * _Discard_ - Discard the entire message.
  * _Error_ - Report an error.
  * _Split_ - Split the message into smaller pieces (Default)

### Connection Options
* **connectionCacheSize** - Size of the connection cache (number of connections which are kept alive). [Integer](Data-types) Default: 5

* **address** - Network address. [Layout](Data-types)  
The network address can be:
  * tcp://host:port - TCP (auto select IPv4/IPv6)
  * tcp4://host:port - force TCP/IPv4 
  * tcp6://host:port - force TCP/IPv6
  * udp://host:port - UDP (auto select IPv4/IPv6)
  * udp4://host:port - force UDP/IPv4
  * udp6://host:port - force UDP/IPv6
  * http://host:port/pageName - HTTP using POST verb
  * https://host:port/pageName - HTTPS using POST verb
  For SOAP-based webservice support over HTTP use WebService target.

* **keepConnection** - Indicates whether to keep connection open whenever possible. [Boolean](Data-types) Default: True

* **maxConnections** - Maximum current connections. 0 = no maximum. `Integer` Default: `16`. Not used if _keepConnection_ is `true`.
  > Introduced with NLog v4.2.1. Default became `16` with NLog v4.5 (Before `0`)

* **onConnectionOverflow** - Action that should be taken if the will be more connections than _maxConnections_. 
  > Introduced with NLog v4.2.1. Default became `Block` with NLog v4.5 (Before `AllowNewConnnection`)
  
  Possible values:
  * _AllowNewConnnection_ - Just allow it. 
  * _Block_ - Block until there's more room in the queue. (default)
  * _DiscardMessage_ - Discard the connection item.

* **maxQueueSize** - Maximum queue size for a single connection. 0 means no limit. `Integer`. Default: 10000 (Before NLog 5.0 the default was 0)
  > NLog 4.6.7 enabled queue-support for http/https and NLog 4.7.1 activated this setting for http/https.
  > NLog 5.0.0 enabled queue-support for UDP.

* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  > Introduced with NLog 5.0
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

### Payload Options
* **includeSourceInfo** - Indicates whether to include source info (file name and line number) in the information sent over the network. Default: `false`.

* **includeCallSite** - Indicates whether to include call site (class and method name) in the information sent over the network. Default: `false`.

* **includeNLogData** - Indicates whether to include NLog-specific extensions to log4j schema. Default: `true`.

* **IncludeEventProperties**  - Include all events properties of a logevent? Default: `false`.
  > Before NLog 5.0 option was named **IncludeAllProperties**
* **IncludeScopeProperties** - Indicates whether to include [[ScopeContext Properties|ScopeProperty-Layout-Renderer]] dictionary. Default: `false`.
  > Before NLog 5.0 option was named **IncludeMdlc** or **IncludeMdc** 

* **IncludeScopeNested**  - Indicates whether to include [[ScopeContext Nested Stack|ScopeNested-Layout-Renderer]] as NDC. Default: `false`.
  > Before NLog 5.0 option was named **IncludeNdlc**

* **ScopeNestedSeparator**  - NDC item separator. Default:
  > Before NLog 5.0 option was named **NdlcItemSeparator**

* **includeNdc** - Indicates whether to include [[ScopeContext Nested Stack|ScopeNested-Layout-Renderer]]. Default: `false`.

* **ndcItemSeparator** - NDC item separator. Default: 

* **appInfo** - AppInfo field. By default it's the friendly name of the current AppDomain.

* **loggerName** - Logger field. By default it's the output of `${logger}`
  > Introduced in NLog 4.5

* **formattedMessage** - Message field. By default it's the output of `${message}`
  > Introduced in NLog 5.3

* **parameter** - Additional context properties that should be included.
  * **name** - Name of Parameter. Required.
  * **layout** - The [layout](Layouts) for the Parameter-Value. Required.

## Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog throwConfigExceptions="true">

  <targets>
    <target name="log4view" xsi:type="NLogViewer" address="udp://127.0.0.1:5001" />
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="log4view" />
  </rules>
</nlog>
```

Available Log4J-XML viewers (See also [LogViewer Tools](Tools))
- [Sentinel](https://github.com/yarseyah/sentinel) - Avoid using TCP since not complete.
- [Log2Console](https://github.com/Statyk7/log2console)
- [Logazmic](https://github.com/ihtfw/Logazmic)
- [Loginator](https://github.com/dabeku/Loginator)
- [Logbert](https://github.com/couchcoding/Logbert)
- [LogViewer](https://sourceforge.net/projects/styort-logviewer/)
- [Lilith](https://github.com/huxi/lilith)
- [OtrosLogViewer](https://github.com/otros-systems/otroslogviewer)

Notice that most Log4J-XML viewers will drop messages and stall when NLog sends messages at full speed. One can consider to throttle NLog like this:


```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog throwConfigExceptions="true">

  <targets>
    <target name="throttle_log4view" type="AsyncWrapper" timeToSleepBetweenBatches="50" batchSize="1" overflowAction="Block">
      <target name="log4view" type="NLogViewer" address="tcp://127.0.0.1:5001" newline="true" />
    </target>
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="throttle_log4view" />
  </rules>
</nlog>
```