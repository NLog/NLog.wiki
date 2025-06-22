Replaces a string in the output of another layout with another string. 

> Platforms Supported: **All** 

## Configuration Syntax
```
${replace:searchFor=String:wholeWords=Boolean:replaceWith=String
         :ignoreCase=Boolean:inner=Layout}
```

## Parameters

### Search/Replace Options
* **searchFor** - Text to search for. `String`
* **replaceWith** - Replacement string.
* **ignoreCase** - Indicates whether to ignore case when searching. `Boolean` Default: `False`
* **wholeWords** - Indicates whether to search for whole words. `Boolean` Default: `False`

### Transformation Options
* **inner** - Wrapped layout. Layout


## RegEx not supported
NLog v6 does not support Regular Expressions (RegEx), and have removed these options:

* **regex** - Indicates whether regular expressions should be used when searching. `Boolean` Default: `False`
* **replaceGroupName** - Specifies group name for [Matched Subexpressions](https://docs.microsoft.com/en-us/dotnet/standard/base-types/grouping-constructs-in-regular-expressions), where it will perform replace of all matches with that group name. Ex. `(?<groupname>subexpression)`
  > Introduced with NLog 3.1
* **compileRegex** - Compiles the Regex. Setting this to `true` can improve regex performance, but costs memory. `Boolean` Default: `False`
  > Introduced with NLog 4.7

If needing Regular Expressions, then one can use [${regex-replace}](RegEx-Replace-Layout-Renderer) from [NLog.RegEx](https://www.nuget.org/packages/NLog.RegEx)-nuget-package.

### RegEx Examples
Replace sensitive data, that starts with `password=` or `password:`

```xml
<variable name="replacePasswords"
  value="${replace:inner=${message}:searchFor=(?i)(?&lt;=password[=\:])(.*?)(?=(\;|$| )):replaceWith=******:regex=true}" />
```

Truncate after token, search for `,` and replace everything after with empty string:

```xml
<variable name="truncateAfterComma"
  value="${replace:inner=${aspnet-request-ip}:searchFor=,.*:replaceWith=:regex=true}" />
```

With Regular Expressions keep in mind the [content escaping rules](https://github.com/nlog/nlog/wiki/Configuration-file#content-escaping) to escape special characters in Regex. Specifically `}` and `\`. So for example the regular expression `(\d{3})+` would need to be escaped like so in your configuration

```xml
<variable name="messageNoDigits" 
  value="${replace:inner=${message}:searchFor=(\\d{3\})+:replaceWith=:regex=true}" />
```

There is a dedicated layout [${replace-newlines}](https://github.com/NLog/NLog/wiki/Replace-NewLines-Layout-Renderer) for replacing / removing newlines (handles both Unix and Windows newlines)