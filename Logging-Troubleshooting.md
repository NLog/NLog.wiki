## Possible causes

When no log output is produced, the issue may originate in NLog configuration, the application, or the runtime environment. Common causes include:

* NLog cannot find the configuration file. Ensure `NLog.config` has:
  * **Build Action** = Content
  * **Copy to Output Directory** = Copy if newer
* The configuration file contains invalid XML or NLog configuration errors.
* Logging rules do not match the logger name or log level.
* The logging code is never executed.
* The application exits before logs are flushed. Call `NLog.LogManager.Shutdown()` during application shutdown to [flush pending events](https://github.com/nlog/nlog/wiki/Tutorial#Best-practices-for-using-NLog).
* The logging target fails at runtime (e.g., missing file permissions).
* Log output is written to an unexpected location.
* A different configuration is used at deployment time (overriding the expected `NLog.config`).
* Environment differences (hosting, container, or filesystem) compared to local development.

## Troubleshooting steps

These steps help isolate the problem area:
**configuration loading → initialization → rule matching → target writing → application execution**

---

### 1. Verify configuration file loading

Ensure `NLog.config` is located in the application’s base directory and is actually loaded at runtime.

* Ensure `NLog.config` has:

  * Build Action = Content
  * Copy to Output Directory = Copy if newer
* On Linux, file name must be `nlog.config` (case-sensitive)
* Some NuGet packages may modify `Web.config` or `App.config` and override logging configuration
* Avoid the deprecated [NLog.Config](https://www.nuget.org/packages/NLog.Config/) NuGet package, which may overwrite or reset configuration during deployment
* Verify that the deployed configuration matches the expected version

---

### 2. Enable configuration exception reporting

Enable configuration error visibility:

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

---

### 3. Enable InternalLogger

Enable the [NLog InternalLogger](https://github.com/NLog/NLog/wiki/Internal-logging) and use the output to help diagnose configuration loading, routing, and target issues.

It can also reveal permission issues, file access errors, and target initialization failures.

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

---

### 4. Enable InternalLogger early in startup

If no InternalLogger output appears, then logging configuration may be initialized at different location in the application (or not at all).

Configuration loading attempt is performed when the first Logger is created. Try to enable [NLog InternalLogger](https://github.com/NLog/NLog/wiki/Internal-logging) from code at application startup **before any logger usage**.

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

        var logger = LogManager.GetLogger("foo");
        logger.Info("Program started");

        LogManager.Shutdown();
    }
}
```

---

### 5. Simplify logging rules

Remove rule complexity to eliminate matching issues.

Also ensure logs are flushed before exit via `LogManager.Shutdown()`.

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

If no logs appear, verify that the logging call is actually executed.

---

### 6. Enable runtime exception reporting (last resort)

Enable runtime exception propagation only for diagnostics:

```csharp
NLog.LogManager.ThrowExceptions = true;
```

This disables internal error handling and may cause application crashes. Do not use in production.

> ⚠️ `throwConfigExceptions="true"` applies to configuration errors only at startup. While `ThrowExceptions = true` applies to runtime logging errors and may crash the application .

```csharp
class Program
{
    static void Main()
    {
        NLog.LogManager.ThrowExceptions = true; // TODO Remove after troubleshooting

        NLog.Common.InternalLogger.LogLevel = LogLevel.Debug;
        NLog.Common.InternalLogger.LogToConsole = true;
        NLog.Common.InternalLogger.LogFile = @"c:\temp\nlog-internal.txt";

        var logger = LogManager.GetLogger("foo");
        logger.Info("Program started");

        LogManager.Shutdown();
    }
}
```

---

### 7. Verify output location

If logs are written successfully but not found:

* Check the resolved file path
* Remember that relative paths depend on the working directory, not the installation directory
* Prefer:

  * Absolute paths (e.g., `c:\logs\log.txt`)
  * `${basedir}\log.txt`

---

## Other tools and techniques

External tools can help determine whether the issue is inside NLog or the environment:

* [Process Monitor](http://technet.microsoft.com/en-us/sysinternals/bb896645.aspx) — file access, permission, and I/O tracing
* [Process Explorer](http://technet.microsoft.com/en-us/sysinternals/bb896653.aspx) — handles, threads, and runtime diagnostics

---

## Key questions to guide troubleshooting

Focus on observable behavior:

* Is the configuration loaded?
* Is the logger initialized?
* Is the logging call executed?
* Is the log event routed?
* Is the target writing successfully?

Answering these typically identifies the failing component quickly.