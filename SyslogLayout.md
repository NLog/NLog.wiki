A specialized layout that renders to Syslog Server Format.

> Platforms Supported: **All** - Requires nuget-package [NLog.Targets.Network](https://www.nuget.org/packages/NLog.Targets.Network)

```xml
<target name="syslogFile" xsi:type="File" fileName="syslog-file.txt" >
      <layout xsi:type="SyslogLayout" includeEventProperties="Boolean" excludeProperties="Comma-separated list (string)">
            <Rfc3164>false</Rfc3164>
            <Rfc5424>true</Rfc5424>
            <StructuredDataParam name="String" layout="Layout" /><!-- repeated -->
       </layout>
</target>
```

### Layout Options
* **Rfc5424** - [Rfc5424](https://datatracker.ietf.org/doc/html/rfc5424) as Syslog Format. Default = true.

* **Rfc3164** - [Rfc3164](https://datatracker.ietf.org/doc/html/rfc3164) as Syslog Format. Default = false.

* **SyslogHostName** - Hostname of the sender machine. Default = `${hostname}`

* **SyslogAppName** - Name of the device / application / process sending the Syslog-message. Default = `${processname}`

* **SyslogProcessId** - Process Id or Process Name or Logger Name. Default = `${processid}`

* **SyslogMessage** - Syslog Message Payload. Default = `${message}${onexception:|}${exception:format=shortType,message}`.

* **SyslogMessageId** - EventId to recognize the Syslog Message Type.

* **SyslogLevel** - Syslog Level Mapping.

* **SyslogFacility** - Syslog Device Facility. Default = User

* **SyslogTimestamp** - Syslog DateTime Format when Rfc5424. Default = `${date:format=o}`

* **IncludeEventProperties** - Include all properties from the log events when Rfc5424. Default = `true`.

* **ExcludeEmptyProperties** - Exclude event properties with value null or empty when Rfc5424. Default = `false`.
  > Introduced with NLog.Targets.Network v6.1.6

* **ExcludeProperties** - Comma separated string with names which properties to exclude when Rfc5424. Case insensitive. Default empty.
  > Introduced with NLog.Targets.Network v6.1.6

* **StructuredDataId** - Prefix for StructuredData when Rfc5424. Default = meta

* **StructuredDataParam**
  * **name** - Structured property-name when Rfc5424
  * **layout** - Structured property-value [layout](Layouts)