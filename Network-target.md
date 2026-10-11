Sends log messages over the network using Tcp / Udp / Tls / Http / Https

> Platforms Supported: **All** - Requires nuget-package [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network) since NLog v6

For SOAP-based webservice support over HTTP and HTTPS use [WebService target](https://github.com/NLog/NLog/wiki/WebService-target), and if needing batch-support to HTTP/HTTPS-EndPoint use [NLog.Targets.HttpClient](https://www.nuget.org/packages/NLog.Targets.HttpClient).

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Network"
          name="String"
          address="Layout"
          onOverflow="Enum"
          newLine="Boolean"
          lineEnding="CRLF|LF|CR|Null|None"
          layout="Layout"
          maxMessageSize="Integer"
          encoding="Encoding"
          connectionCacheSize="Integer"
          maxConnections="Integer"
          maxQueueSize="Integer"
          keepConnection="Boolean"
          onConnectionOverflow="Enum"
          keepAliveTimeSeconds="Integer"
          sslProtocols="Enum" 
/>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Payload Options

* **layout** - Layout used to format log messages. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`

* **encoding** - Encoding to be used. [Encoding](Data-types) Default: utf-8

* **newLine** - Indicates whether to append newline at the end of log message. [Boolean](Data-types) Default: False

* **lineEnding** - Line Ending to be used if _newLine_ is set to true. `LineEndingMode` Default: `CRLF`. Not used if _newLine_ is `false`. Introduced in 4.3.8.
Possible values:
  * _CRLF_ - Carriage Return and Line Feed (ASCII 13, ASCII 10). (default)
  * _CR_ - Carriage Return (ASCII 13).
  * _LF_ - Line Feed (ASCII 10).
  * _NULL_ - Null terminator (ASCII 0)
  * None - No end of line characters.

* **compress** - Use compression to reduce message size. Default: `None`
  > Introduced with NLog 5.0
  * **None** - No compression (Default)
  * **GZip** - GZip with optimal compression
  * **GZipFast** - GZip with fastest compression

* **compressMinBytes** - Use compression only when message size is higher than limit to reduce overhead in cpu-usage and additional headers. Default: `0`
  > Introduced with NLog 5.0

* **maxMessageSize** - Maximum message size in bytes. [Integer](Data-types) Default: 65000
  > Notice when using UDP and the message-size exceeds MTU-size (default 1500 bytes), then IP fragmentation will happen. If network-switch/router has DontFragment enabled, then it will drop large network packets. Usually UDP is only used on local network since no authentication or security, and the network-switch seldom has DontFragment enabled (or under your control to be configured).

* **onOverflow** - Action that should be taken if the message-size is larger than _maxMessageSize_.
Possible values:
  * _Discard_ - Discard the entire message.
  * _Error_ - Report an error.
  * _Split_ - Split the message into smaller pieces (Default)

### Connection Options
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

* **keepConnection** - Indicates whether to keep connection open whenever possible. Not used for stateless protocols (= http, https) [Boolean](Data-types) Default: `True`

* **connectionCacheSize** - Size of the connection cache (number of connections which are kept alive). [Integer](Data-types) Default: 5  

* **maxConnections** - Maximum current connections when _keepConnection_ = false. 0 = no limit. `Integer` Default: `100` (Before NLog 5.0 the default was 0) 
  > Introduced in NLog 4.2.1

* **onConnectionOverflow** - Action that should be taken when open connections are higher than limit _maxConnections_.
  > Introduced in NLog 4.2.1.

  Possible enum values:
  * _Discard_ - Discard new messages when reaching limit (Default) (Before NLog 5.0 it was enum value _DiscardMessage_)
  * _Grow_ - Send message and ignore limit (Before NLog 5.0 it was enum value _AllowNewConnnection_)
  * _Block_ - Block until pending connections has been freed.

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
  > Introduced in NLog.Targets.Network v6.0

* **SslCertificatePassword** - When password is needed for loading SSL certificate from local file using **SslCertificateFile**
  > Introduced in NLog.Targets.Network v6.0

* **SslCertificateThumbprint** - Enables loading SSL certificate using thumbprint from operating system store (First CurrentUser, then LocalMachine)
  > Introduced in NLog.Targets.Network v6.1.6