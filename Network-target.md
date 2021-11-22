Sends log messages over the network using Tcp / Udp / Tls / Http / Https

> Platforms Supported: **All**

For SOAP-based webservice support over HTTP and HTTPS use [WebService target](https://github.com/NLog/NLog/wiki/WebService-target).

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Network"
          name="String"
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
          address="Layout"
          keepAliveTimeSeconds="Integer"
          sslProtocols="Enum" 
/>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **onQueueOverflow** - Action that should be taken if pending queue of messages is larger than _maxQueueSize_.
  > Introduced with NLog 5.0
  * _Discard_ - Discard the entire message (Default)
  * _Grow_ - Ignore limit and grow the queue.
  * _Block_ - Block until queue is below limit.

* **onOverflow** - Action that should be taken if the message is larger than _maxMessageSize_.
Possible values:
  * _Discard_ - Discard the entire message.
  * _Error_ - Report an error.
  * _Split_ - Split the message into smaller pieces (Default)

* **newLine** - Indicates whether to append newline at the end of log message. [Boolean](Data-types) Default: False

* **layout** - Layout used to format log messages. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`

* **maxMessageSize** - Maximum message size in bytes. [Integer](Data-types) Default: 65000

* **maxQueueSize** - Maximum queue size. Not used for UDP. Will removes messages if too many. 0 is no max. `Integer`. Default: 10000 (Before NLog 5.0 the default was 0)
  > NLog 4.6.7 enabled queue-support for http/https and NLog 4.7.1 activated this setting for http/https.
  > NLog 5.0.0 enabled queue-support for UDP.

* **encoding** - Encoding to be used. [Encoding](Data-types) Default: utf-8

* **lineEnding** - Line Ending to be used if _newLine_ is set to true. `LineEndingMode` Default: `CRLF`. Not used if _newLine_ is `false`. Introduced in 4.3.8.
Possible values:
  * _CRLF_ - Carriage Return and Line Feed. (default)
  * _CR_ - Carriage Return.
  * _LF_ - Line Feed.
  * _Null_ - Null terminator (\0).
  * _None_ - No end of line characters.

### Connection Options
* **connectionCacheSize** - Size of the connection cache (number of connections which are kept alive). [Integer](Data-types) Default: 5  

* **keepConnection** - Indicates whether to keep connection open whenever possible. Not used for stateless protocols (= http, https) [Boolean](Data-types) Default: `True`

* **maxConnections** - Maximum current connections when _keepConnection_ = false. 0 = no limit. `Integer` Default: `100` (Before NLog 5.0 the default was 0) 
  > Introduced in NLog 4.2.1

* **onConnectionOverflow** - Action that should be taken when open connections are higher than limit _maxConnections_.
  > Introduced in NLog 4.2.1.

  Possible enum values:
  * _Discard_ - Discard new messages when reaching limit (Default) (Before NLog 5.0 it was enum value _DiscardMessage_)
  * _Grow_ - Send message and ignore limit (Before NLog 5.0 it was enum value _AllowNewConnnection_)
  * _Block_ - Block until pending connections has beeen freed. 

* **KeepAliveTimeSeconds** - Idle time before first TCP keep-alive probe is sent. Faster detection of stale TCP connections. Currently only implemented for TCP. `Integer`. Default: 0 (Disabled)
  > Introduced in NLog 4.6

* **sslProtocols** - Get or set the SSL/TLS protocols. Default no SSL/TLS is used. Currently only implemented for TCP. Invalid certificates are **not** supported.
  > Introduced in NLog 4.6

  Possible values (combination allowed, comma separated):
  * *None* - No SSL/TLS is used
  * *Default* - Accepts *Tls* or *Ssl3*
  * *Ssl2* - really not recommended
  * *Ssl3* - not recommended
  * *Tls* -  TLS 1.0
  * *Tls11* -  TLS 1.1
  * *Tls12* -  TLS 1.2

* **address** - Network address. [Layout](Data-types)  
The network address can be:
  * tcp://host:port - TCP (auto select IPv4/IPv6) (not supported on Windows Phone 7.0)
  * tcp4://host:port - force TCP/IPv4 (not supported on Windows Phone 7.0)
  * tcp6://host:port - force TCP/IPv6 (not supported on Windows Phone 7.0)
  * udp://host:port - UDP (auto select IPv4/IPv6, not supported on Silverlight and on Windows Phone 7.0)
  * udp4://host:port - force UDP/IPv4 (not supported on Silverlight and on Windows Phone 7.0)
  * udp6://host:port - force UDP/IPv6 (not supported on Silverlight and on Windows Phone 7.0)
  * http://host:port/pageName - HTTP using POST verb
  * https://host:port/pageName - HTTPS using POST verb

### Performance Tuning Options
* _optimizeBufferReuse_ - Reduce logging overhead, by allowing buffer reuse. Default: `True`
  > Introduced with NLog v4.4.2. Default became `True` with NLog v4.5