Wraps the result of another layout output at specified line length.

> Platforms Supported: **All** 

> Introduced in NLog 4.3.4

## Configuration Syntax
```
${wrapline=Integer:inner=Layout}
```

or by using ambient property to modify output of other layout renderer:

```
${other:wrapline=Integer}
```

## Parameters
### Transformation Options
* **inner** - Wrapped layout. Layout.  Default attribute.
* **wrapline** - Indicates wrapping position. Integer greater than 0. Default: 80

## Examples

```
${wrapline:${message}}
${wrapline:Inner=${message}:WrapLine=80}
${message:wrapline=80}

```
