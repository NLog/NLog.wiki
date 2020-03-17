Replaces a new lines in the output of another layout with a string.

> Platforms Supported: **All** 

> Introduced in NLog 4.1

> For general purpose search and replace there is also [${replace}](https://github.com/nlog/NLog/wiki/Replace-Layout-Renderer)

# Configuration Syntax
`${replace-newlines:replacement=String}`

## Parameters
* **replacement** - Text to replace newlines with. Default is `" "` (space)

## Examples

Examples are using the MDC:

```c#
MappedDiagnosticsContext.Set("foo", "bar" + System.Environment.NewLine + "123");
```

### To space
```
${replace-newlines:${mdc:foo}}
```
Will result in "bar 123"

### To other char
```
${replace-newlines:replacement=|:${mdc:foo}}
```
Will result in "bar|123"