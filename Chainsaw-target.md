Sends log messages to the remote instance of Chainsaw application from log4j. 

> Platforms Supported: **All**

This target inherits from the [Network Target](Network-target), and so it has also all the properties of the Network Target available. Using the [[Log4JXmlEventLayout]] to produce Log4J XML output.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Chainsaw"
          name="String"
          layout="Layout"
          newLine="Boolean"
          onOverflow="Enum"
          maxMessageSize="Integer"
          encoding="Encoding"
          connectionCacheSize="Integer"
          address="Layout"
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
    <parameter layout="Layout" name="String"/><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Instance of Log4JXmlEventLayout that is used to format log messages. [Layout](Layout) Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`

* **encoding** - Encoding to be used. [Encoding](Data-types) Default: utf-8

* **newLine** - Indicates whether to append newline at the end of log message. [Boolean](Data-types) Default: False

* **lineEnding** - Line Ending to be used if _newLine_ is set to true. `LineEndingMode` Default: `CRLF`. Not used if _newLine_ is `false`. Introduced in 4.3.8.
Possible values:
  * _CRLF_ - Carriage Return and Line Feed. (default)
  * _CR_ - Carriage Return.
  * _LF_ - Line Feed.
  * _None_ - No end of line characters.

* **maxMessageSize** - Maximum message size in bytes. [Integer](Data-types) Default: 65000

* **onOverflow** - Action that should be taken if the message-size is larger than _maxMessageSize_.
Possible values:
  * _Discard_ - Discard the entire message.
  * _Error_ - Report an error.
  * _Split_ - Split the message into smaller pieces (Default)

* **maxQueueSize** - Maximum queue size. Not used for UDP. Will removes messages if too many. 0 is no max. `Integer`. Default: 10000 (Before NLog 5.0 the default was 0)
  > NLog 4.6.7 enabled queue-support for http/https and NLog 4.7.1 activated this setting for http/https.
  > NLog 5.0.0 enabled queue-support for UDP.

* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  > Introduced with NLog 5.0
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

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

* **maxQueueSize** - Maximum queue size. Not used for UDP. Will removes messages if too many. 0 is no max. `Integer`. Default: 10000 (Before NLog 5.0 the default was 0)
  > NLog 4.6.7 enabled queue-support for http/https and NLog 4.7.1 activated this setting for http/https.
  > NLog 5.0.0 enabled queue-support for UDP.

* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  > Introduced with NLog 5.0
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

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

* **WriteThrowableCData** - Write Exception as CDATA in log4j:throwable xml-element (Not supported by all viewers). Default: `false`

* **parameter** - Additional context properties that should be included.
  * **name** - Name of Parameter. Required.
  * **layout** - The [layout](Layouts) for the Parameter-Value. Required.