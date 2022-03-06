The current process executable directory of the application.

> Platforms Supported: **Limited** (Not supported for NetStandard1.3)

> Introduced in NLog v4.7.1.

> See also [${basedir}](https://github.com/NLog/NLog/wiki/BaseDir-Layout-Renderer), [${specialfolder}](https://github.com/NLog/NLog/wiki/Special-Folder-Layout-Renderer), [${currentdir}](https://github.com/NLog/NLog/wiki/CurrentDir-Layout-Renderer), [${tempdir}](https://github.com/NLog/NLog/wiki/TempDir-Layout-Renderer)

## Configuration Syntax

`${processdir:dir=String:file=String}`

## Parameters

### Advanced Options
* **dir:** Name of the directory to be Path.Combine()'d with the process directory.

* **file:** Name of the file to be Path.Combine()'d with the process directory.

## Remarks
This is the same as using `${basedir:processDir=true}`.

See also: [FileTarget FileName Directory](https://github.com/NLog/NLog/wiki/File-target#filename-directory)