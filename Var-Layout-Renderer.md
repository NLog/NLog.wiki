Render a NLog variable. The variable value can be set from the XML config and/or the API. 

> Platforms Supported: **All**

> Introduced in 4.1, see also [news post](https://nlog-project.org/2015/08/31/nlog-4-1-0-is-now-available.html)

> ⚠️ NLog Config Variables works like global variables. They should NOT be use to capture local context for output. There are much better ways for logging local [[context]].

> Performance is better when using NLog variables directly in config file (Ex. `${myvar}`), instead of using this layout renderer that always performs dynamic lookup (Ex. `${var:myvar}`). But this layout renderer reacts to NLog variables being modified at runtime.

> Modifying NLog variables at runtime together with NLog configuration changes/reload can cause unexpected changes to NLog variables and produce unexpected output. Instead use [[GDC layout renderer]] when not making use of embedded layout-renderers.

> When having layout-renderers embedded in NLog variables, then it can produce unexpected output if not threadsafe. Usually only happens for custom user-defined layout-renderers, as nearly all NLog default ones are threadsafe.

## Configuration Syntax
```
${var:name=String:default=String}
```

## Parameters

* **name** - Name of the NLog variable. Required.
* **default** - Default value to be used when the variable is not set.
Not used if _name_ is `null`

## Example

```xml
<nlog>
  <variable name="user" value="admin" />
  <variable name="password" value="realgoodpassword" />      
  <targets>
    <target name="debug" type="Debug" layout="${message} and ${var:user}=${var:password}" />
  </targets>
  <rules>
    <logger name="*" minlevel="Debug" writeTo="debug" />
  </rules>
</nlog>
```

### API

```c#
// create or edit
LogManager.Configuration.Variables["user"] = "admin";
LogManager.Configuration.Variables["password"] = "123";
// or remove
LogManager.Configuration.Variables.Remove("password");
```

## Notes
* Variables can be changed, deleted and created from the API
* A default value can be configured for a variable, e.g. `${var:password:default=unknown}`
* The old variables can still be used and so this is completely backwards-compatible.
* the `<variable>` is optional if no default is needed
* Variables configured at runtime will be reset on `autoReload="true"`, unless also using `keepVariablesOnReload="true"`
* Variables configured at runtime will be reset when new NLog LoggingConfiguration is assigned (This is not the case for [[GDC layout renderer]])