Left part of a text. 

Introduced in NLog 4.6
   
Related:

- [${substring}](substring-layout-renderer)
- [${right}](substring-layout-renderer)

## Configuration Syntax

```xml
${left:inner=Layout:length=Integer}
```
  
Read more about using the [Configuration File](Configuration-file).
    
## Parameters
        
### Transformation Options
* _inner_ - Wrapped layout. [DefaultParameter] so Inner: is not required if it's the first [`Layout`](Data-types)

* _length_ - Length in characters. [`Integer`](Data-types) Required.
