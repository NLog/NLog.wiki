Replaces a string in the output of another layout with another string. 

> Platforms Supported: **All** 

## Configuration Syntax
```
${replace:searchFor=String:wholeWords=Boolean:replaceWith=String
         :ignoreCase=Boolean:regex=Boolean:inner=Layout}
```

## Parameters
### Search/Replace Options
* **searchFor** - Text to search for. `String`
* **replaceWith** - Replacement string.
* **ignoreCase** - Indicates whether to ignore case when searching. `Boolean` Default: `False`
* **wholeWords** - Indicates whether to search for whole words. `Boolean` Default: `False`
* **regex** - Indicates whether regular expressions should be used when searching. `Boolean` Default: `False`
* **replaceGroupName** - Specifies group name for [Matched Subexpressions](https://docs.microsoft.com/en-us/dotnet/standard/base-types/grouping-constructs-in-regular-expressions), where it will perform replace of all matches with that group name. Ex. `(?<groupname>subexpression)`
  > Introduced with NLog 3.1
* **compileRegex** - Compiles the Regex. Setting this to `true` can improve regex performance, but costs memory. `Boolean` Default: `False`
  > Introduced with NLog 4.7

### Transformation Options
* **inner** - Wrapped layout. Layout

## Example
Custom level mapping:

```xml
<variable name="lvl"
  value="${replace:inner=${level:uppercase=true}:searchFor=FATAL:replaceWith=CRITICAL}" />
```

Strip illegal filename characters from logger name:

```xml
<variable name="loggerFileName" 
  value="${replace:inner=${logger}:searchFor=(\\.[\\w]+)+:replaceWith=:regex=true}" />
```

There is a dedicated layout [${replace-newlines}](https://github.com/NLog/NLog/wiki/Replace-NewLines-Layout-Renderer) for replacing / removing newlines (both Unix and Windows newlines)