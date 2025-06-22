Renders contents of the specified file. Example if having a flat file containing a special setting value.

> Platforms Supported: **All** (Removed with NLog v6 - Instead to setup [custom layout-renderer](https://github.com/NLog/NLog/wiki/How-to-write-a-custom-layout-renderer) with method-delegate)

## Configuration Syntax
```
${file-contents:encoding=Encoding:fileName=Layout}
```

## Parameters
### File Options
* **encoding** - Encoding used in the file.Encoding
* **fileName** - Name of the file.Layout

## Notes
If the file content doesn't change, then adding the option `:cached=true` will give a performance boost.