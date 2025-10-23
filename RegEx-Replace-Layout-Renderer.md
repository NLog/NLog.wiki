RegEx for replacing a string in the output of another layout with another string.

> Platforms Supported: **All** - Requires nuget-package [NLog.RegEx](https://www.nuget.org/packages/NLog.RegEx)

There is also [${replace}](Replace-Layout-Renderer) if not needing RegEx-support.

## Configuration Syntax
```
${regex-replace:searchFor=String:wholeWords=Boolean:replaceWith=String
         :ignoreCase=Boolean:inner=Layout}
```

## Parameters

### Search/Replace Options
* **searchFor** - Text to search for. `String`
* **replaceWith** - Replacement string.
* **ignoreCase** - Indicates whether to ignore case when searching. `Boolean` Default: `False`
* **wholeWords** - Indicates whether to search for whole words. `Boolean` Default: `False`
* **replaceGroupName** - Specifies group name for [Matched Subexpressions](https://docs.microsoft.com/en-us/dotnet/standard/base-types/grouping-constructs-in-regular-expressions), where it will perform replace of all matches with that group name. Ex. `(?<groupname>subexpression)`
* **compileRegex** - Compiles the Regex. Setting this to `true` can improve regex performance, but costs memory. `Boolean` Default: `False`

## Examples
Replace sensitive data, that starts with `password=` or `password:`

```xml
<variable name="replacePasswords"
  value="${replace:inner=${message}:searchFor=(?i)(?&lt;=password[=\:])(.*?)(?=(\;|$| )):replaceWith=******:regex=true}" />
```

Truncate after token, search for `,` and replace everything after with empty string:

```xml
<variable name="truncateAfterComma"
  value="${regex-replace:inner=${aspnet-request-ip}:searchFor=,.*:replaceWith=:regex=true}" />
```

With Regular Expressions keep in mind the [content escaping rules](https://github.com/nlog/nlog/wiki/Configuration-file#content-escaping) to escape special characters in Regex. Specifically `}` and `\`. So for example the regular expression `(\d{3})+` would need to be escaped like so in your configuration

```xml
<variable name="messageNoDigits" 
  value="${regex-replace:inner=${message}:searchFor=(\\d{3\})+:replaceWith=:regex=true}" />
```

There is a dedicated layout [${replace-newlines}](https://github.com/NLog/NLog/wiki/Replace-NewLines-Layout-Renderer) for replacing / removing newlines (handles both Unix and Windows newlines)