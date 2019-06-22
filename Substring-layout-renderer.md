Substring the result

> Platforms Supported: **All** 

> Introduced in NLog 4.6

Related:

- [${left}](left-layout-renderer)
- [${right}](right-layout-renderer)
   
## Configuration Syntax

```xml
${substring:inner=Layout:length=Integer:start=Integer}
```
  
Read more about using the [Configuration File](Configuration-file).
    
## Parameters
        
### Transformation Options
* _inner_ - Wrapped layout. [DefaultParameter] so Inner: is not required if it's the first [`Layout`](Data-types)

* _length_ - Length in characters. If <c xmlns="">null</c>, then the whole string [`Integer`](Data-types) Required. Default: `null`
      

* _start_ - Start index. [`Integer`](Data-types) Default: `0`
      
