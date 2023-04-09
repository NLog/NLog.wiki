`finalMinLevel` is an option that can be used on NLog logging rules to
filter logs by level. It is conceptually similar to the combination of
the `maxLevel` and `final` option.

The main reason for the `finalMinLevel` option is to easily silence
all noisy loggers from one subcomponent (like `Microsoft.*`), while
overriding this behavior for a single logger of that subcomponent
(like `Microsoft.Hosting.Lifetime`). This is similar to how the
default logging framework and configuration works in Microsoft Extension Logging.

`finalMinLevel` is intended for configurations that have a
catch-all logger at the bottom.

Here's a small example to start with: if logs coming from
`Microsoft.*` should only be logged if the log level is `Warn` or
higher, and all other logs should be logged if the level is `Info` or
higher, then the following configuration could be used:

```xml
<rules>
    <logger name="Microsoft.*" maxLevel="Info" final="true" />
    <logger name="*" minLevel="Info" writeTo="console" />
</rules>
```

The same can be achieved with `finalMinLevel`:

```xml
<rules>
    <logger name="Microsoft.*" finalMinLevel="Warn" />
    <logger name="*" minLevel="Info" writeTo="console" />
</rules>
```

In both examples, the first rule is a "black hole" that swallows the
applicable logs. Also keep in mind that the order of loggers is always
very important.

The advantage of `finalMinLevel` is that it is easier to read,
comprehend and reduces the configuration required, especially with
more complex configurations. Additionally, it allows overriding
previous `finalMinLevel` filters, such a pattern is not possible
otherwise.

## Compatibility

`finalMinLevel` is available starting from NLog 5.0.

## Levels

The following table describes which log levels are enabled depending
on the `finalMinLevel` value:

| FinalMinLevel | Enabled log levels                        |
|---------------|-------------------------------------------|
| Trace         | Trace, Debug, Info, Warn, Error and Fatal |
| Debug         | Debug, Info, Warn, Error and Fatal        |
| Info          | Info, Warn, Error and Fatal               |
| Warn          | Warn, Error and Fatal                     |
| Error         | Error and Fatal                           |
| Fatal         | Fatal                                     |

## Overrides

As mentioned before, `finalMinLevel` can override previous rules. For
example, if we want `Warn` logs of higher from `Microsoft.*`, but
`Info` logs or higher from `Microsoft.Hosting.Lifetime`, then this is
a possible configuration:

```xml
<rules>
    <logger name="Microsoft.Hosting.Lifetime*" minLevel="Info" writeTo="console" />
    <logger name="Microsoft.*" maxLevel="Info" final="true" />
    <logger name="*" minLevel="Info" writeTo="console" />
</rules>
```

Notice that the order is important here. It would not work if the
first two rules were reversed. It also requires repeating the
`writeTo` target.

It can be simplified with `finalMinLevel`:

```xml
<rules>
    <logger name="Microsoft.*" finalMinLevel="Warn" />
    <logger name="Microsoft.Hosting.Lifetime*" finalMinLevel="Info" />
    <logger name="*" minLevel="Info" writeTo="console" />
</rules>
```

Keep in mind that the order is still important. If the `"Microsoft.*`
and `Microsoft.Hosting.Lifetime*` were reversed, then `Microsoft.*`
would override `Microsoft.Hosting.Lifetime*` and both would be set to
`Warn`.

## Default .NET logging configuration

A new, modern ASP.NET project is bootstrapped with the following
logging configuration in `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```

This configuration is not used by NLog by default since NLog 5.0. If
you want NLog to use this configuration, then explicitly specify
`RemoveLoggerFactoryFilter = false` on `NLogProviderOptions` when
calling `UseNLog()`. This is however a workaround, the preferred
solution is to use NLog specific configuration.

The same can be configured through `NLog.config`:

```xml
<rules>
    <logger name="Microsoft.*" finalMinLevel="Warn" />
    <logger name="Microsoft.Hosting.Lifetime*" finalMinLevel="Info" />
    <logger name="*" minLevel="Info" writeTo="console" />
</rules>
```

Notice that the logger named `Microsoft.Hosting.Lifetime*` overrides
the `Microsoft.*` logger.

## Complete example

This example also filters logs from `System.*` and separates
informative logs and error logs between the `stdout` and `stderr`
output streams.

It is a good configuration for new ASP.NET projects.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <targets>
    <target name="stdout" xsi:type="Console" />
    <target name="stderr" xsi:type="Console" error="true" />
  </targets>

  <rules>
    <logger name="System.*" finalMinLevel="Warn" />
    <logger name="Microsoft.*" finalMinLevel="Warn" />
    <logger name="Microsoft.Hosting.Lifetime*" finalMinLevel="Info" />
    <logger name="*" minLevel="Info" maxLevel="Warn" writeTo="stdout" />
    <logger name="*" minLevel="Error" writeTo="stderr" />
  </rules>
</nlog>
```

## FinalMinLevel in combination with minLevel

It can be useful to combine `finalMinLevel` with `MinLevel`. Suppose
there's a sub-module `RequestLogger` that should have its own
dedicated log-target, but at the same time all `Error` or higher logs
should flow to the catch-all log-target. This can be achieved through:

```xml
<logger name="RequestLogger" minLevel="Debug" writeTo="requestTarget" finalMinLevel="Error" />
<logger name="*" minLevel="Info" writeTo="catchAllTarget" />
```

It is conceptually similar to:

```xml
<logger name="RequestLogger" minLevel="Debug" writeTo="requestTarget" />
<logger name="RequestLogger" maxLevel="Warn" final="true" />
<logger name="*" minLevel="Info" writeTo="catchAllTarget" />
```

All logs coming from `RequestLogger` with a level between `Debug` and
higher will be logged to `requestTarget`. All other logs with a level
`Info` or higher will be logged to `catchAllTarget`, including `Error`
and `Fatal` logs from `RequestLogger`.