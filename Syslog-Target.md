Sends log messages to the remote instance of Syslog Server.

> Platforms Supported: **All**

> Introduced with NLog 6.0 as part of the [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network)-nuget-package

This target inherits from the [Network Target](Network-target), and so it has also all the properties of the Network Target available. Using the [[SyslogLayout]] to produce Syslog output.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Syslog"
          name="String"
          address="Layout">
            <Rfc3164>false</Rfc3164>
            <Rfc5424>true</Rfc5424>
            <StructuredDataParam name="String" layout="Layout" /><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Payload Options
* **layout** - Instance of SyslogLayout that is used to format log messages. [Layout](Data-types) Default: [[SyslogLayout]]

* **SyslogHostName** - Hostname of the sender machine. Default = `${hostname}`

* **SyslogAppName** - Name of the device / application / process sending the Syslog-message. Default = `${processname}`

* **SyslogProcessId** - Process Id or Process Name or Logger Name. Default = `${processid}`

* **SyslogMessage** - Syslog Message Payload. Default = `${message}${onexception:|}${exception:format=shortType,message}`.

* **SyslogMessageId** - EventId to recognize the Syslog Message Type.

* **SyslogLevel** - Syslog Level Mapping.

* **SyslogFacility** - Syslog Device Facility. Default = User

* **SyslogTimestamp** - Syslog DateTime Format when Rfc5424. Default = `${date:format=o}`

* **StructuredDataId** - Prefix for StructuredData when Rfc5424. Default = meta

* **IncludeEventProperties** - Include all properties from the log events when Rfc5424. Default = `true`.

* **StructuredDataParam**
  * **name** - Structured property-name when Rfc5424
  * **layout** - Structured property-value [layout](Layouts)

* **newLine** - Indicates whether to append newline at the end of log message. [Boolean](Data-types) Default: False

* **lineEnding** - Line Ending to be used if _newLine_ is set to true. `LineEndingMode` Default: `CRLF`. Not used if _newLine_ is `false`.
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

* **connectionCacheSize** - Size of the connection cache (number of connections which are kept alive). [Integer](Data-types) Default: 5

* **maxConnections** - Maximum current connections. 0 = no maximum. `Integer` Default: `16`. Not used if _keepConnection_ is `true`.

* **onConnectionOverflow** - Action that should be taken when open connections are higher than limit _maxConnections_.
  
  Possible enum values:
  * _Discard_ - Discard new messages when reaching limit (Default) (Before NLog 5.0 it was enum value _DiscardMessage_)
  * _Grow_ - Send message and ignore limit (Before NLog 5.0 it was enum value _AllowNewConnnection_)
  * _Block_ - Block until pending connections has beeen freed. 

* **maxQueueSize** - Maximum queue size for a single connection. 0 means no limit. `Integer`. Default: 10000 (Before NLog 5.0 the default was 0)

* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

## Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog throwConfigExceptions="true">

  <targets>
    <target xsi:type="SysLog" name="SyslogTcp" address="tcp://localhost:514">
      <Rfc3164>false</Rfc3164>
      <Rfc5424>true</Rfc5424>
      <StructuredDataParam name="ThreadId" layout="${ThreadId}" />
    </target>
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="syslog" />
  </rules>
</nlog>
```