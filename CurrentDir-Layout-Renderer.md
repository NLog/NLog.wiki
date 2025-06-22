The current working directory of the application.

> Platforms Supported: **All**

> Introduced in NLog v4.5.

> See also [${basedir}](https://github.com/NLog/NLog/wiki/BaseDir-Layout-Renderer), [${specialfolder}](https://github.com/NLog/NLog/wiki/Special-Folder-Layout-Renderer), [${processdir}](https://github.com/NLog/NLog/wiki/ProcessDir-Layout-Renderer), [${tempdir}](https://github.com/NLog/NLog/wiki/TempDir-Layout-Renderer)

## Configuration Syntax

`${currentdir:dir=String:file=String}`

## Parameters

### Advanced Options
* **dir:** Name of the directory to be Path.Combine()'d with the current directory.

* **file:** Name of the file to be Path.Combine()'d with the current directory.

## Notes
Applications can [change their current directory](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.setcurrentdirectory), so NLog resolves the current directory without caching. If not expecting current directory to be changed, then enabling caching will improve performance: `${currentdir:cached=true}`

See also: [FileTarget FileName Directory](https://github.com/NLog/NLog/wiki/File-target#filename-directory)