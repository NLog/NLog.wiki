Writes log message to the Windows Event Log.

> Platforms Supported: **Limited** Windows only and requires nuget-package [NLog.WindowsEventLog package](https://www.nuget.org/packages/NLog.WindowsEventLog) since NLog 5.0

## Configuration Syntax
```xml
<targets>
  <target xsi:type="EventLog"
          name="String"
          layout="Layout"
          machineName="String"
          source="Layout" 
          category="Layout"
          eventId="Layout"
          log="String"
          maxKilobytes="long"
          maxMessageLength="Integer" />
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Layout used to format log messages. [Layout](Layouts) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`. Note: max size of 31839 characters (limitation of the `EventLog` API)

### Event Log Options
* **machineName** - Name of the machine on which Event Log service is running. Default: `.`  
  > NLog 6.0 changed property-type from string to NLog [[Layout]].
* **source** - Value to be used as the event Source. By default this is the friendly name of the current AppDomain.
  > NLog 4.0 changed property-type from string to NLog [[Layout]].
* **category** - [Layout<short>](Layouts) that renders event Category.  The categories must be predefined for the specified _source_ and needs to be numeric.
  > NLog 5.0 changed property-type from string to NLog [[Layout]].
* **eventId** - [Layout<int>](Layouts) that renders event ID. 
  > NLog 5.0 changed property-type from standard NLog [[Layout]] to typed-layout.
* **eventLogEntryType** - [Layout<EventLogEntryType>](Layouts) that renders [EventLogEntryType](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.eventlogentrytype). Default: Use LogLevel
  > NLog 5.0 changed property-type from standard NLog [[Layout]] to typed-layout.
* **log** - Name of the Event Log to write to. This can be System, Application or any user-defined name. Default: Application
  > NLog 6.0 changed property-type from string to NLog [[Layout]].
* **MaxMessageLength** - The message length limit to write to the Event Log. There are [various message length limit that depends on the OS.](https://support.microsoft.com/en-us/kb/957662 "Recommended settings for event log sizes in Windows")
  > Introduced in NLog 4.3 with default-value: 16,384, and bumped to 30,000 with NLog v5.0.2 .
  > NLog 6.0 changed property-type from integer to NLog [[Layout]].
* **onOverflow** - Action to take when a log message is larger than the _MaxMessageLength_ option. Available actions are:
   * _Truncate_ - Truncates the message before writing to the Event Log. This is the default.
   * _Split_ - Splits the message and writes multiple entries to the Event Log. Warning: the message layout will be spread across multiple Event Log entries; if there is an application reading and parsing the Event Log, split messages will not have the expected layout of a log entry.
   * _Discard_ - Discards of the message. It will not be written to the Event Log.
* **MaxKilobytes**  - maximum Event log size in kilobytes. `null` is default (512KB). Value should be multiples of 64 and between 64 and 4194240. Note, this requires admin rights.
  > Introduced in NLog 4.4.10 .
  > NLog 6.0 changed property-type from integer to NLog [[Layout]].

## Notes
When writing to the Windows EventLog, the EventLog-Source must be registered. NLog will automatically attempt to register the EventLog-Source if the application is running with necessary permissions. Alternatively, one must explicitly perform the EventLog-Source registration during application install.
- [Installing Targets](https://github.com/NLog/NLog/wiki/Installing-targets) will only register EventLog-Source if _source_ is static (Not using layout renderers).
- A simple PowerShell command can be used to register an EventLog-Source (run PowerShell as Administrator):
    ```PowerShell
    New-EventLog -LogName Application -Source "MySourceName"
    ```
    *NOTE*: It may be necessary to restart the Windows Event Log Service (or, alternatively, reboot the computer) after making a change to the EventLog-Source registration in order for the change to take effect.

Notice a specific EventLog-source can only be registered for writing to a single named EventLog. Windows gives the illusion of multiple EventLogs, but all LogEvents are stored in the same blob where the EventLog-name is more like a category. The Windows Registry Database controls where the LogEvents from registered EventLog-source should be shown. If changing an EventLog-source to write to a different EventLog, then the change will not be applied until having restarted Windows (or restarted the EventLog-Windows-Service).

The Event Log has a limit in the number of bytes in a message. From [MSDN](https://msdn.microsoft.com/en-us/library/xzwc042w(v=vs.110).aspx#Anchor_1):

> The message string is longer than 31,839 bytes (32,766 bytes on Windows operating systems before Windows Vista).

## Example
```xml
<targets>
    <target xsi:type="EventLog"
            name="EventLogTarget"
            source="MyApplicationName"
            eventId="${event-properties:EventId:whenEmpty=0}"
            layout="${message}${newline}${exception:format=ToString}" />
</targets>
<rules>
    <logger name="ApplicationEventLog" writeTo="EventLogTarget" />
</rules>
```

```c#
NLog.LogManager.GetLogger("ApplicationEventLog").WithProperty("EventdId", 42).Error("Kilroy was here");
```
