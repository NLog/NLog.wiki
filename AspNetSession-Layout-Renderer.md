ASP.NET Item Variable from Session Items Dictionary 

> Platforms Supported: **All**

## Configuration Syntax
```
${aspnet-session:variable=String:evaluateAsNestedProperties:boolean:ValueType=String|Int32}
```

## Parameters
### Rendering Options
* **variable** - Session variable name.
* **EvaluateAsNestedProperties** - boolean. Default: `false`. Evaluate the `variable` as nested properties. The dots in the `variable` are special interpreted. See example below.
* **ValueType** - Only for ASP.NET Core. Type of the value. `String` (default) or `Int32`. Introduced in NLog.Web.AspNetCore 4.9.3. _Please note: you won't get an error when retrieving a int (set with `Session.SetInt32(..)`) with valuetype `string`, but an incorrect value. We can't unfortunately recognize the type of the value inside the ASP.NET Core session._

## Remarks
Use this layout renderer to insert the value of the specified variable stored in the ASP.NET Session dictionary.

## Examples

Log the username in the session.

In the C# code:
```c#
Session["username"] = "johnDoe";
```

Config:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    <targets>
        <target name="logfile" xsi:type="File" fileName="file.txt" />
    </targets>

    <rules>
        <logger name="*" minlevel="Info" writeTo="logfile" layout="${aspnet-session:Variable=Username}" />
    </rules>
</nlog>
```
Will print "JohnDoe"
#### EvaluateAsNestedProperties

In the C# code:
```c#
Session["user"] = new UserInfo { Name= "johnDoe", Id = 100};
```

Config:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    <targets>
        <target name="logfile" xsi:type="File" fileName="file.txt" />
    </targets>

    <rules>
        <logger name="*" minlevel="Info" writeTo="logfile" layout="${aspnet-session:Variable=User.Name:EvaluateAsNestedProperties=true}" />
    </rules>
</nlog>
```
Will print "JohnDoe"
