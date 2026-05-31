## Possible causes

When you get no log output, the issue may be in NLog, the application, or the runtime environment. Common causes include:

- NLog cannot find the configuration file. Ensure `NLog.config` in Visual Studio has `Build Action = Content` and `Copy to Output Directory = Copy if newer`
- The configuration file contains invalid XML or configuration errors.
- Logging rules do not match the logger name or log level.
- The application never reaches the logging code.
- The application exits before targets are flushed. Call `NLog.LogManager.Shutdown()` during application shutdown to [flush pending events](https://github.com/nlog/nlog/wiki/Tutorial#Best-practices-for-using-NLog).
- There is a runtime problem with the target (for example missing user permissions).
- Log output is written to a different location than expected.
- Application deployment includes a different NLog configuration that takes precedence.
- Environment, hosting, container, or filesystem configuration differs from local development.

## Troubleshooting steps

The goal of the following steps is to narrow down where the failure occurs: configuration loading, logger initialization, log routing, target writing, or application execution.

1. **Verify that NLog finds the configuration file**

It is recommended to use `NLog.config` file located in the same directory as the application. Before investigating targets or logging rules, first confirm that the intended configuration file is being loaded.

- Ensure NLog.config has `Build Action = Content` and `Copy to Output Directory = Copy if newer`.
- On Linux, ensure the filename is `nlog.config` in lowercase. 
- Some NuGet packages automatically modify Web.config, App.config, or similar files and may overwrite custom NLog configuration.
- Do NOT use the deprecated [NLog.Config](https://www.nuget.org/packages/NLog.Config/)-NuGet-package which can overwrite or reset `NLog.config` file during deployment.
- Verify the deployed configuration matches the expected version.

2. **Enable NLog configuration exceptions**

If the configuration file is found, enable `throwConfigExceptions="true"` to surface configuration-loading errors instead of silently ignoring them.
```xml
<nlog throwConfigExceptions="true">
    <targets>
       ...
    </targets>
    <rules>
       ...
    </rules>
</nlog>
```

3. **Enable NLog InternalLogger**

If configuration loading succeeds, enable the [NLog InternalLogger](https://github.com/NLog/NLog/wiki/Internal-logging). This helps determine whether the issue occurs during configuration loading, log routing, or target writing.

The InternalLogger can also reveal permission issues, file access failures, and target initialization problems.
```xml
<nlog internalLogLevel="Debug"
      internalLogFile="c:\temp\nlog-internal.txt"
      internalLogToConsole="true"
      throwConfigExceptions="true">
    <targets>
       ...
    </targets>
    <rules>
       ...
    </rules>
</nlog>
```

4. **Enable NLog InternalLogger before logger initialization**

If [NLog InternalLogger](https://github.com/NLog/NLog/wiki/Internal-logging) produces no output, a common cause is that the configuration never loads or loads before InternalLogger is enabled.

Configuration is loaded when the first logger is created. Enable InternalLogger before any static logger initialization.

```csharp
class Program
{
    // Temporarily disable static logger initialization
    // readonly static Logger = LogManager.GetCurrentClassLogger();

    static void Main()
    {
        NLog.Common.InternalLogger.LogLevel = NLog.LogLevel.Debug;
        NLog.Common.InternalLogger.LogToConsole = true;
        NLog.Common.InternalLogger.LogFile = @"c:\temp\nlog-internal.txt";

        Logger logger = LogManager.GetLogger("foo");
        logger.Info("Program started");

        LogManager.Shutdown();
    }
}
```

5. **Simplify logging rules**

To eliminate rule-matching issues, temporarily use a rule that matches all logger names and all log levels.

Also ensure logs are flushed before application shutdown. Ex. by calling `NLog.LogManager.Shutdown()`.
```xml
<nlog throwConfigExceptions="true">
  <targets>
    <target name="file" type="File" fileName="${basedir}/log.txt" />
    <target name="console" type="Console" />
  </targets>
  <rules>
    <logger name="*" minLevel="Trace" writeTo="file,console" />
  </rules>
</nlog>
```
If logs still do not appear, verify that the logging call is actually executed by the application.

6. **Enable ThrowExceptions as a last resort**

If previous steps do not identify the issue, temporarily enable `LogManager.ThrowExceptions = true`.

This setting is intended for diagnostics and unit testing. It disables some of NLog's recovery behavior and should NOT be used in Production as it can cause application crashes.

⚠️ `throwConfigExceptions="true"` and `throwExceptions="true"` are different settings. The former reports configuration-loading problems, while the latter causes runtime exceptions to be surfaced and cause application crashes.

```csharp
class Program
{
    static void Main()
    {
        NLog.LogManager.ThrowExceptions = true; // TODO Remove after troubleshooting

        NLog.Common.InternalLogger.LogLevel = LogLevel.Debug;
        NLog.Common.InternalLogger.LogToConsole = true;
        NLog.Common.InternalLogger.LogFile = @"c:\temp\nlog-internal.txt";

        Logger logger = LogManager.GetLogger("foo");
        logger.Info("Program started");

        LogManager.Shutdown();
    }
}
```

7. **Verify the output location**

If NLog reports successful writes but no log file is found, verify the target path.

Relative paths are resolved against the application's working directory, which may differ from the application's installation directory.

Prefer fully qualified paths (Ex. `c:\logs\log.txt`) or `${basedir}` (Ex. `${basedir}\log.txt`) when troubleshooting.

## Other troubleshooting tools and techniques

External tools can help determine whether the issue is inside NLog or elsewhere in the application environment.

- [Process Monitor](http://technet.microsoft.com/en-us/sysinternals/bb896645.aspx) can show which files are being read, written, or denied access.
- [Process Explorer](http://technet.microsoft.com/en-us/sysinternals/bb896653.aspx) can help investigate permissions, handles, threading, deadlocks, and other system-level issues.

When troubleshooting, focus on observed evidence:

- Is the configuration loaded?
- Is the logger initialized?
- Is the logging call executed?
- Is the log event routed?
- Is the target writing successfully?

Answering those questions usually identifies the failing component quickly.