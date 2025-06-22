Sends log messages to the remote instance of Log4J XML Viewer applications (Like Chainsaw).

> Platforms Supported: **All** (nuget-package [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network) is required)

> Introduced with NLog 6.0 where [[Chainsaw-Target]] and [[NLogViewer-Target]] was merged together into this.

This target inherits from the [Network Target](Network-target), and so it has also all the properties of the Network Target available. Using the [[Log4JXmlEventLayout]] to produce Log4J XML output.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Log4JXml"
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
          includeNdc="Boolean">
    <parameter name="String" layout="Layout" /><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].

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

* **address** - Network address. [Layout](Layout)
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

* **onConnectionOverflow** - Action that should be taken when open connections are higher than limit _maxConnections_.
  > Introduced with NLog v4.2.1. Default became `Block` with NLog v4.5 (Before `AllowNewConnnection`)
  
  Possible enum values:
  * _Discard_ - Discard new messages when reaching limit (Default) (Before NLog 5.0 it was enum value _DiscardMessage_)
  * _Grow_ - Send message and ignore limit (Before NLog 5.0 it was enum value _AllowNewConnnection_)
  * _Block_ - Block until pending connections has beeen freed. 

* **maxQueueSize** - Maximum queue size for a single connection. 0 means no limit. `Integer`. Default: 10000 (Before NLog 5.0 the default was 0)
  > NLog 4.6.7 enabled queue-support for http/https and NLog 4.7.1 activated this setting for http/https.
  > NLog 5.0.0 enabled queue-support for UDP.

* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  > Introduced with NLog 5.0
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

* **KeepAliveTimeSeconds** - Idle time before first TCP keep-alive probe is sent. Faster detection of stale TCP connections. Currently only implemented for TCP. `Integer`. Default: 0 (Disabled)
  > Introduced in NLog 4.6

* **SendTimeoutSeconds** - Waiting time before TCP socket send-operation fails with timeout error. Default wait forever when network cable unplugged and tcp-buffer becomes full. `Integer`. Default: 0 (Disabled)
  > Introduced in NLog 5.3.4

* **NoDelay** - Disable the delayed ACK timer, and avoid delay of 200 ms. Default = true.
  > Introduced in NLog 5.5. Before NLog 6.0 it was default = false.

* **sslProtocols** - Enables SSL/TLS protocols. Default no SSL/TLS is used. Currently only implemented for TCP. Invalid certificates are **not** supported.
  > Introduced in NLog 4.6

  Possible values (combination allowed, comma separated):
  * *None* - No SSL/TLS is used
  * *Default* - Accepts *Tls* or *Ssl3*
  * *Ssl2* - really not recommended
  * *Ssl3* - not recommended
  * *Tls* -  TLS 1.0
  * *Tls11* -  TLS 1.1
  * *Tls12* -  TLS 1.2

* **SslCertificateFile** - Enables loading SSL certificate from local file, instead of injecting into operating system cache (Blank value means disable SSL certificate validation)
  > Introduced in NLog 6.0

* **SslCertificatePassword** - When password is needed for loading SSL certificate from local file using **SslCertificateFile**
  > Introduced in NLog 6.0

### Payload Options
* **IncludeEventProperties**  - Include all events properties of a logevent? Default: `true`.
  > Before NLog 5.0 option was named **IncludeAllProperties** and had default `false`.

* **IncludeScopeProperties** - Indicates whether to include [[ScopeContext Properties|ScopeProperty-Layout-Renderer]] dictionary. Default: `false`.
  > Before NLog 5.0 option was named **IncludeMdlc** or **IncludeMdc** 

* **includeSourceInfo** - Indicates whether to include source info (file name and line number) in the information sent over the network. [Boolean](Data-types)  

* **includeCallSite** - Indicates whether to include call site (class and method name) in the information sent over the network. [Boolean](Data-types)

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
    <target name="log4j" xsi:type="Chainsaw" address="udp://127.0.0.1:5001" />
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="log4j" />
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
    <target name="throttle_log4j" type="AsyncWrapper" timeToSleepBetweenBatches="100" batchSize="1" overflowAction="Block">
      <target name="log4j" type="Log4JXml" address="tcp://127.0.0.1:5001" newline="true" />
    </target>
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="throttle_log4j" />
  </rules>
</nlog>
```