Sends log messages to the remote instance of Graylog Server using Graylog Extended Log Format (GELF).

> Platforms Supported: **All**

This target inherits from the [Network Target](Network-target), and so it has also all the properties of the Network Target available. Using the [[GelfLayout]] to produce GELF JSON output.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Gelf"
          name="String"
          address="Layout">
    <gelffield name="String" layout="Layout" /><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Instance of GelfLayout that is used to format log messages. [Layout](Data-types) Default: [[GelfLayout]]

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

### Payload Options
* **GelfHostName** - Graylog Message Host-field. Default = `${hostname}`

* **GelfShortMessage** - Graylog Message Short-Message-field (Truncates when longer than 250 chars). Default = `${message}`

* **GelfFullMessage** - Graylog Message Full-Message-field. Default = `${message}`

* **GelfFacility** - Legacy Graylog Message Facility-field. Default = `null`

* **IncludeEventProperties** - Include all properties from the log events. Default = `true`.

* **IncludeScopeProperties** - Include all scope-properties from the ScopeContext. Default = `false`.

* **ExcludeEmptyProperties** - Exclude null/empty properties. Default = `false`.

* **ExcludeProperties** - Comma separated string with names which properties to exclude.

* **IncludeProperties** - Comma separated string with names which properties to explicitly include.

* **GelfField**
  * **name** - Required. The name of the JSON-key
  * **layout** - The [layout](Layouts) for the JSON-value (Can be a nested JsonLayout)

## Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog throwConfigExceptions="true">

  <targets>
    <target name="graylog" xsi:type="gelf" address="http://localhost:12201/gelf" />
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="graylog" />
  </rules>
</nlog>
```