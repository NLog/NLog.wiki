Writes log message to the Event Log. 

> Platforms Supported: **Limited** (Only available for Net35, Net40, Net45 and NetStandard 2.0. Note: NetStandard 2.0 must use [NLog.WindowsEventLog package](https://www.nuget.org/packages/NLog.WindowsEventLog))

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
<!-- note: source is a string in NLog before 4.0 -->
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Layout used to format log messages. [Layout](Layouts) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`. Note: max size of 16384 characters (limitation of the `EventLog` API)

### Performance Options
* **OptimizeBufferReuse** - Reduce logging overhead, by allowing buffer reuse. Default: `True`
  > Introduced with NLog v4.4.2. Default became `True` with NLog v4.5

### Event Log Options
* **machineName** - Name of the machine on which Event Log service is running. Default: `.`  
* **source** - Value to be used as the event Source. By default this is the friendly name of the current AppDomain. From NLog 4.0 this is layoutable(Layouts). 
* **category** - [Layout](Layouts) that renders event Category.  The categories must be predefined for the specified _source_ and needs to be numeric.   
* **eventId** - [Layout](Layouts) that renders event ID. 
* **log** - Name of the Event Log to write to. This can be System, Application or any user-defined name. Default: Application
* **MaxMessageLength** - The message length limit to write to the Event Log. There are [various message length limit that depends on the OS.](https://support.microsoft.com/en-us/kb/957662 "Recommended settings for event log sizes in Windows") Therefore, be careful for the value. Default: 16,384. If given value is zero or negative, then Exception will be thrown. Introduced in NLog 4.3.
* **onOverflow** - Action to take when a log message is larger than the _MaxMessageLength_ option. Available actions are:
   * _Truncate_ - Truncates the message before writing to the Event Log. This is the default.
   * _Split_ - Splits the message and writes multiple entries to the Event Log. Warning: the message layout will be spread across multiple Event Log entries; if there is an application reading and parsing the Event Log, split messages will not have the expected layout of a log entry.
   * _Discard_ - Discards of the message. It will not be written to the Event Log.
* **MaxKilobytes**  - maximum Event log size in kilobytes. `null` is default (512KB). Value should be multiples of 64 and between 64 and 4194240. Note, this requires admin rights. Introduced in NLog 4.4.10

## Notes
When writing to the Windows EventLog, then the Event-Source must be registered. NLog will automatically attempt to register the Event-Source, if the application is running with necessary permissions. Alternative one must explicit perform the Event-Source registration during application install.
- [Installing Targets](https://github.com/NLog/NLog/wiki/Installing-targets) will only register Event-Source if _source_ is static (Not using layout renderers).
- Simple PowerShell command to register Event-Source (run PowerShell as Administrator):

  > New-EventLog -LogName Application -Source "MySourceName"

Notice that a single EventLog-source can only exist in a single named EventLog. Windows gives the illusion of multiple EventLogs, but all LogEvents  are stored in the same blob where the EventLog-name is more like a category. The Windows Registry Database controls where the LogEvents from registered EventLog-source should be shown. If having registered an EventLog-source to write into a special EventLog, then it cannot write to another EventLog. If having changed an EventLog-source to write to a different EventLog, then the change will not be applied until having restared Windows (or restarted the EventLog-Windows-Service).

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
