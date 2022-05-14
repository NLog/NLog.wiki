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

* **newLine** - Indicates whether to append newline at the end of log message. [Boolean](Data-types) Default: False

* **onOverflow** - Action that should be taken if the message is larger than maxMessageSize.  
Possible values:
  * Discard - Discard the entire message.
  * Error - Report an error.
  * Split - Split the message into smaller pieces.

* **maxMessageSize** - Maximum message size in bytes. [Integer](Data-types) Default: 65000
* **encoding** - Encoding to be used. [Encoding](Data-types) Default: utf-8

* **lineEnding** - Line Ending to be used if _newLine_ is set to true. `LineEndingMode` Default: `CRLF`. Not used if _newLine_ is `false`. Introduced in 4.3.8.
Possible values:
  * _CRLF_ - Carriage Return and Line Feed. (default)
  * _CR_ - Carriage Return.
  * _LF_ - Line Feed.
  * _None_ - No end of line characters.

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

* **onConnectionOverflow** - Action that should be taken if the will be more connections than _maxConnections_. 
  > Introduced with NLog v4.2.1. Default became `Block` with NLog v4.5 (Before `AllowNewConnnection`)
  
  Possible values:
  * _AllowNewConnnection_ - Just allow it. 
  * _Block_ - Block until there's more room in the queue. (default)
  * _DiscardMessage_ - Discard the connection item.

* **maxQueueSize** - Maximum queue size. Only used for TCP (not http/https/udp). Will removes messages when if too many. 0 is no max. `Integer`. Default: 0

### Payload Options
* **IncludeEventProperties**  - Include all events properties of a logevent? Default: `false`.
  > Before NLog 5.0 option was named **IncludeAllProperties**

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

* **parameters** - The collection of parameters. Each parameter contains a mapping between NLog layout and a named parameter. [Collection](Data-types)  
Each collection item is represented by <parameter /> element with the following attributes:
  * _layout_ - Layout that should be use to calcuate the value for the parameter. [Layout](Layout) Required.
  * _name_ - Viewer parameter name. Required.