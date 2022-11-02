Converts the result of another layout output to lower case. 

> Platforms Supported: **All** 

## Configuration Syntax
```
${lowercase:lowercase=Boolean:inner=Layout:culture=Culture}
```

or by using ambient property to modify output of other layout renderer:

```
${other:lowercase=Boolean}
```

## Parameters
### Transformation Options
* **lowercase** - Indicates whether lower case conversion should be applied. Boolean Default: True. Required when using as ambient. 
* **inner** - Wrapped layout. Layout
* **culture** - Culture used for rendering. Culture

## Examples

```
${lowercase:${level}}
${lowercase:Inner=${level}}
${level:lowercase=true}
```