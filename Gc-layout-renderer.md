The information about the garbage collector. 

> Platforms Supported: **All**

## Configuration Syntax
```
${gc:property=Enum}
```

## Parameters
### Rendering Options
* **property** - Property to retrieve. Default: TotalMemory  
  Possible values:
  * CollectionCount0 - The number of Gen0 collections.
  * CollectionCount1 - The number of Gen1 collections.
  * CollectionCount2 - The number of Gen2 collections.
  * MaxGeneration - Maximum generation number supported by GC.
  * TotalMemory - Current heap size in bytes (ignoring memory fragmentation).
  * TotalMemoryForceCollection - Current heap size in bytes (after having forced full garbage collection)