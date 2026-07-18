Sends log messages by email using SMTP protocol. 

> Platforms Supported: **All**  - Requires nuget-package [NLog.Targets.Mail](https://www.nuget.org/packages/NLog.Targets.Mail) since NLog v6, or alternative [MailKit](https://www.nuget.org/packages/NLog.MailKit)

- Can also be combined with [FallbackGroup](FallbackGroup-target) to fallback to alternative SMTP-server on error. See example [here](#mail-target-wrapped-by-fallbackgroup-target).
- Can also be combined with [BufferingWrapper](BufferingWrapper-target) and [AutoFlushWrapper](AutoFlushWrapper-target) to group multiple logevents into a single email.
- Can also be combined with [LimitingWrapper](LimitingWrapper-target) to throttle the number of emails.
- Can also be combined with [FilteringWrapper](FilteringWrapper-target) to avoid repeating identical emails.

## Configuration Syntax
```xml
<targets>
  <target xsi:type="Mail"
          name="String"
          header="Layout"
          footer="Layout"
          layout="Layout"
          html="Boolean"
          addNewLines="Boolean"
          replaceNewlineWithBrTagInHtml="Boolean"
          encoding="Encoding"
          subject="Layout"
          to="Layout"
          bcc="Layout"
          cc="Layout"
          from="Layout"
          body="Layout"
          smtpUserName="Layout"
          enableSsl="Boolean"
          secureSocketOption="None|Auto|SslOnConnect|StartTls|StartTlsWhenAvailable"*
          smtpPassword="Layout"
          smtpAuthentication="Enum"
          smtpServer="Layout"
          smtpPort="Integer"
          useSystemNetMailSettings="Boolean"
          deliveryMethod="Enum"
          pickupDirectoryLocation="String"
          timeout="Integer"
          skipCertificateValidation="Boolean"
          priority="Layout">
     <mailheader name="header-name" layout="header-value" /> <!-- repeatable -->
 </target>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **header** - Header for the message-body. [Layout](Data-types)

* **footer** - Footer for the message-body. [Layout](Data-types)

* **layout** - Text to be rendered for message-body. [Layout](Data-types) Required. Default: `${message}${newline}`.

* **html** - Indicates whether to send message as HTML instead of plain text. [Boolean](Data-types) Default: `false`

* **addNewLines** - Indicates whether to add new lines between log entries. [Boolean](Data-types)

* **replaceNewlineWithBrTagInHtml** - Indicates whether NewLine characters in the body should be replaced with `<br/>` tags. [Boolean](Data-types) Default: `false`

* **encoding** - Encoding to be used for sending e-mail. [Encoding](Data-types) Default: `UTF-8`

### Message Options
* **subject** - Mail subject. [Layout](Data-types) Required. Default: Message from NLog on ${machinename}

* **to** - Recipients' email addresses separated by semicolons (e.g. john@domain.com;jane@domain.com). [Layout](Data-types).

* **bcc** - BCC email addresses separated by semicolons (e.g. john@domain.com;jane@domain.com). [Layout](Data-types)

* **cc** - CC email addresses separated by semicolons (e.g. john@domain.com;jane@domain.com). [Layout](Data-types)

* **from** - Sender's email address (e.g. joe@domain.com). [Layout](Data-types) Required.

* **body** - Same as _Layout_ property. Mail message body (repeated for each log message send in one mail). [Layout](Data-types) Default: `${message}${newline}` 

* **priority** - The mail message priority. `Low` / `Normal` / `High`
  - NLog.MailKit v3.2 (and newer) accepts `NonUrgent / Low` , `Normal` , `Urgent / High` (Supports `MimeKit.MessagePriority`)

### SMTP Options
* **smtpServer** - SMTP Server to be used for sending. [Layout](Data-types) Required.

* **smtpPort** - Port number that SMTP Server is listening on. [Integer](Data-types) Default: 25. Note: port 465 isn't working with SSL. See [issue 1226](https://github.com/NLog/NLog/issues/1226)

* **smtpAuthentication** - SMTP Authentication mode. Default: None  
Possible values:
  * _Basic_ - Basic - username and password.
  * _None_ - No authentication.
  * _Ntlm_ - NTLM Authentication using network credentials of user currently logged on (Same as `SmtpClient.UseDefaultCredentials = true`)
  * _OAuth2_ - NLog.Mailkit ver. 6.1.3 (and newer) supports OAuth2 authentication where `SmtpUserName` provides clientid, and `SmtpPassword` provides clientSecret/accessToken.

* **smtpUserName** - Username used to connect to SMTP server (used when SmtpAuthentication is set to "basic"). [Layout](Data-types)

* **smtpPassword** - Password used to authenticate against SMTP server (used when SmtpAuthentication is set to "basic"). [Layout](Data-types)

* **enableSsl** - Indicates whether SSL (secure sockets layer) should be used when communicating with SMTP server. [Boolean](Data-types) Default: False.
  > Notice SMTP/SSL, SMTP over SSL, or SMTPS with port 465 is only supported by [NLog.MailKit](https://www.nuget.org/packages/NLog.MailKit). See [issue 1226](https://github.com/NLog/NLog/issues/1226)  

* **secureSocketOption** - NLog.Mailkit ver. 2.1 (and newer) supports both SSL / TLS encryption. Default: StartTlsWhenAvailable.
Possible values:
  * _None_ - No SSL or TLS encryption should be used.
  * _Auto_ - Allow the MailKit.IMailService to decide which SSL or TLS options to use. If the server does not support SSL or TLS, then no encryption.
  * _SslOnConnect_ - The connection should use SSL or TLS encryption immediately.
  * _StartTls_ - The connection should use TLS encryption immediately.
  * _StartTlsWhenAvailable_ - Elevates the connection to use TLS encryption immediately, when supported by server.

* **useSystemNetMailSettings** - Force using smtp configuration from system.net/mailSettings. [Boolean](Data-types) Default: False

* **timeout** - Indicates the SMTP client timeout in milliseconds. [Integer](Data-types) Default: 10000 (10 seconds)

* **pickupDirectoryLocation** - Gets or sets the folder where applications save mail messages to be processed by the local SMTP server (__introduced in NLog 4.2__).

* **deliveryMethod** - Specifies how outgoing email messages will be handled (__introduced in NLog 4.2__). Default: Network 
Possible values:
  * _Network_ - Email is sent through the network to an SMTP server.
  * _PickupDirectoryFromIis_ - Email is copied to the pickup directory used by a local Internet Information Services (IIS) for delivery.
  * _SpecifiedPickupDirectory_ - Email is copied to the directory specified by the PickupDirectoryLocation property for delivery by an external application.

* **skipCertificateValidation** - NLog.Mailkit ver. 1.1 (and newer) can skip SSL certificate validation check. Maybe useful for self-signed certificates, but not recommended for production.

* **mailheader** - Specify one or more email-message-headers (Ex. `Message-Id`)
  > Introduced with NLog v5.1.3 and NLog.MailKit v5.1

## Remarks

### .NET Standard 1.x / MailKit package

The `SmtpClient` is not part of .NET Standard 1.x. Also notice that the original [SmtpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient) of .NET is obsolete in favor of MailKit:

![image](https://user-images.githubusercontent.com/5808377/44685633-351b0600-aa4c-11e8-9eec-48dd9fadb963.png)

The NLog.MailKit is the Mail target implementation which uses MailKit. Including the NLog.MailKit package will replace the original mail target and has the same options as the original mail target

- `Install-Package NLog.MailKit`

or use

```xml
<PackageReference Include="NLog.MailKit" Version="3.0.0" />
```

And add to your nlog.config:

```xml
<nlog>
  <extensions>
    <add assembly="NLog.MailKit"/>
  </extensions>
  ...
```

Bug/feature requests for NLog.MailKit please [on the NLog.MailKit repo](https://github.com/NLog/NLog.MailKit)

### Application Configuration File
If the application config file contains mail settings, fx.:

```xml
<system.net>
  <mailSettings>
    <smtp from="mail@domain.com" deliveryMethod="SpecifiedPickupDirectory">
      <network host="localhost" port="25"/>
      <specifiedPickupDirectory pickupDirectoryLocation="C:/Temp/Email"/>
    </smtp>
  </mailSettings>
</system.net>
```

These values will be used, if target doesn't override them (see _useSystemNetMailSettings_ attribute).
* NetStandard2.X does not support mail settings in the application config file.


### Email Address Format

It is possible to use an address in format "John Doe &lt;john.doe@example.com&gt;" but the special characters < and > must be escaped. The result would be `John Doe &lt;john.doe@example.com&gt;`

### MailKit Target using Amazon AWS SMTP:

```xml
<target name="MailAWS" xsi:type="Mail"
            smtpServer="email-smtp.us-east-1.amazonaws.com"
            smtpPort="587"
            smtpAuthentication="Basic"
            smtpUserName="xxxxxxxx"
            smtpPassword="xxxxxxxxxx"
            secureSocketOption="StartTls"
            from="logger@xxxx.xxx" to="xxx@gmail.com" />
```



### Mail Target wrapped by [FallbackGroup Target](https://github.com/NLog/NLog/wiki/FallbackGroup-target)

Example configuration for a Mailserver Fallback with multiple hosts.

```xml
<target xsi:type="FallbackGroup" 
        name="mail"
        returnToFirstOnSuccess="true">
    <target xsi:type="Mail"
            name="mailserver1"
            subject="Layout"
            to="Layout"
            from="Layout"
            smtpServer="mx1.example.com" 
            smtpPort="Integer"
            layout="Layout" />
    <target xsi:type="Mail"
            name="mailserver2" 
            subject="Layout"
            to="Layout"
            from="Layout"
            smtpServer="mx2.example.com" 
            smtpPort="Integer"
            layout="Layout" />
</target>
```

### Mail Target send LogEvent history on error

Example configuration that buffers LogEvents and sends entire batch on error LogEvent:
```xml
  <target xsi:type="AutoFlushWrapper" name="MailErrorFlush"
    condition="level >= LogLevel.Error"
    flushOnConditionOnly="true">
     <target xsi:type="BufferingWrapper" name="MailBuffer"
       bufferSize="50"
       overflowAction="Discard">
        <target xsi:type="Mail" name="MailTarget" />
     </target>
  </target>
```

## Using Mail-Target with GMail
`smtpAuthentication="Basic"` enables use of NetworkCredentials for login, which can be used for sending OAuth ClientId (`smtpUserName`) and OAuth ClientSecret/AccessToken (`smtpPassword`). Consider to set `From`-address same as the username to reduce chance to be seen as spam.

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd NLog.xsd">

  <targets>
    <target name="gmail" xsi:type="Mail"
            smtpServer="smtp.gmail.com"
            smtpPort="587"
            enableSsl="true"
            smtpAuthentication="Basic"
            smtpUserName="user@gmail.com"
            smtpPassword="password"
            from="user@gmail.com"
            to="recipient@example.com"
            cc="alice@example.com;bob@example.com;charlie@example.com"
          />
  </targets>

  <rules>
    <logger name="*" minlevel="Debug" writeTo="gmail" />
  </rules>
</nlog>
```