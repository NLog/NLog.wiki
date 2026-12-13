Sends log messages to the remote instance of Splunk Server using Splunk JSON-format using TCP / UDP.

> Platforms Supported: **All** - Requires nuget-package [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network)

This target inherits from the [Network Target](Network-target), and so it has also all the properties of the Network Target available. Using the [[SplunkLayout]] to produce Splunk JSON-format.

For Splunk HTTP Event Collector (HEC) then instead consider using [NLog.Targets.HttpClient](https://www.nuget.org/packages/NLog.Targets.HttpClient) together with [[SplunkLayout]] for NDJSON batching over HTTP.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Splunk"
          name="String"
          address="Layout">
    <splunkField name="String" layout="Layout" /><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Payload Options
* **layout** - Instance of GelfLayout that is used to format log messages. [Layout](Data-types) Default: [[GelfLayout]]

* **SplunkHostName** - Splunk Message Host-field. Default = `${hostname}`

* **SplunkSourceName** - Splunk Message Source-field. Default = `${processname}`

* **SplunkSourceType** - Splunk Message SourceType-field. Default = `null`

* **SplunkIndex** - Splunk Message Index-field. Default = `null`

* **IncludeEventProperties** - Include all properties from the log events. Default = `true`.

* **IncludeScopeProperties** - Include all scope-properties from the ScopeContext. Default = `false`.

* **ExcludeEmptyProperties** - Exclude null/empty properties. Default = `false`.

* **ExcludeProperties** - Comma separated string with names which properties to exclude.

* **SplunkField**
  * **name** - Required. The name of the JSON-key
  * **layout** - The [layout](Layouts) for the JSON-value (Can be a nested JsonLayout)

* **encoding** - Encoding to be used. [Encoding](Data-types) Default: utf-8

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
  * _Discard_ - Discard new messages when reaching limit (Default)
  * _Grow_ - Send message and ignore limit
  * _Block_ - Block until pending connections has been freed. 

* **maxQueueSize** - Maximum queue size for a single connection. 0 means no limit. `Integer`. Default: 10000

* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

* **KeepAliveTimeSeconds** - Idle time before first TCP keep-alive probe is sent. Faster detection of stale TCP connections. Currently only implemented for TCP. `Integer`. Default: 0 (Disabled)

* **SendTimeoutSeconds** - Waiting time before TCP socket send-operation fails with timeout error. Default wait forever when network cable unplugged and tcp-buffer becomes full. `Integer`. Default: 0 (Disabled)

* **NoDelay** - Disable the delayed ACK timer, and avoid delay of 200 ms. Default = true.

* **sslProtocols** - Enables SSL/TLS protocols. Default no SSL/TLS is used. Currently only implemented for TCP. Invalid certificates are **not** supported.
  Possible values (combination allowed, comma separated):
  * *None* - No SSL/TLS is used
  * *Default* - Accepts *Tls* or *Ssl3*
  * *Ssl2* - really not recommended
  * *Ssl3* - not recommended
  * *Tls* -  TLS 1.0
  * *Tls11* -  TLS 1.1
  * *Tls12* -  TLS 1.2

* **SslCertificateFile** - Enables loading SSL certificate from local file, instead of injecting into operating system cache (Blank value means disable SSL certificate validation)

* **SslCertificatePassword** - When password is needed for loading SSL certificate from local file using **SslCertificateFile**

* **SslCertificateThumbprint** - Enables loading SSL certificate using thumbprint from operating system store (First CurrentUser, then LocalMachine)
  > Introduced in NLog.Targets.Network v6.1.6

## Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog throwConfigExceptions="true">

  <extensions>
    <add assembly="NLog.Targets.Network"/>
  </extensions>

  <targets>
    <target name="splunk" xsi:type="splunk" address="http://localhost:12201/gelf" />
  </targets>

  <rules>
    <logger name="*" minlevel="Trace" writeTo="splunk" />
  </rules>
</nlog>
```