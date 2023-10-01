The formatted log message. 

> Platforms Supported: **All**

## Configuration Syntax
```
${message:exceptionSeparator=String:withException=Boolean:raw=Boolean}
```

## Parameters
### Layout Options
* **exceptionSeparator** - String that separates message from the exception.
* **withException** - Indicates whether to log exception along with message. Boolean
* **raw** - Render the unformatted input message without using input parameters (Message-Template for [structured logging](How-to-use-structured-logging)). Boolean
  > Introduced with NLog 4.5

## Ambient Layout Parameters

NLog provides several [text transformations](https://nlog-project.org/config/?tab=layout-renderers), that can be useful. Ex:
- [Truncate](Left-Layout-Renderer) - `${message:truncate=1000}`
- [Replace Newlines](Replace-NewLines-Layout-Renderer) - `${replace-newlines:${message}}`
- [Replace with RegEx support](Replace-Layout-Renderer) - `${replace:inner=${message}:searchFor=abc:replaceWith=xyz}`