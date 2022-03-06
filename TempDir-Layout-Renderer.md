The temporary directory on the local machine.

> Platforms Supported: **All**

> See also [${basedir}](https://github.com/NLog/NLog/wiki/BaseDir-Layout-Renderer), [${processdir}](https://github.com/NLog/NLog/wiki/ProcessDir-Layout-Renderer), [${specialfolder}](https://github.com/NLog/NLog/wiki/Special-Folder-Layout-Renderer), [${currentdir}](https://github.com/NLog/NLog/wiki/CurrentDir-Layout-Renderer)

## Configuration Syntax
```
${tempdir:dir=String:file=String}
```

## Parameters
### Advanced Options
* **dir** - Name of the directory to be Path.Combine()'d with the directory name.
* **file** - Name of the file to be Path.Combine()'d with the directory name.