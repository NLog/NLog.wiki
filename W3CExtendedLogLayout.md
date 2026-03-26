A specialized layout that renders to W3C Extended Log Format (ELF)

> Platforms Supported: **All**

> Introduced with NLog.Web 5.0

```xml
<target name="jsonFile" xsi:type="File" fileName="log-file.json" >
      <layout xsi:type="W3CExtendedLogLayout">
              <directive name="Software" layout="My Web Server" />         <!-- Optional - Can be repeated -->
              <field name="cs-method" layout="${aspnet-request-method}" /> <!-- Optional - Can be repeated -->
       </layout>
</target>
```

Note default fields will be printed, when no fields has been specified. Same behavior for directives.

## Parameters

* **field**
  * **name** - Required. The name of the W3C Extended Field
  * **layout** - The [layout](Layouts) value of the W3C Extended Field

* **directive**
  * **name** - Required. The name of the W3C Extended Header Directive
  * **layout** - The [layout](Layouts) value of the W3C Extended Header Directive