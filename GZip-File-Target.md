Writes LogEvents to file using GZip compression, by extending the standard NLog [[File Target]].

> Platforms Supported: **All** - Requires nuget-package [NLog.Targets.GZipFile](https://www.nuget.org/packages/NLog.Targets.GZipFile)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="GZipFile"
          name="string"
          fileName="Layout"
          layout="Layout"
          compressionLevel="CompressionLevel"
          keepFileOpen="boolean"
          enableArchiveFileCompression="boolean"
          archiveOldFileOnStartup="boolean"
  />
</targets>
```

## Parameters

- **fileName** - Name of the file to write to. [Layout](Data-types) Required.
* **layout** - Text to be rendered. [Layout](Layouts) Required.
  > Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`
- **compressionLevel** - File compression level
  - `Optimal` - Optimize for small file size
  - `Fastest` - Optimize for speed
  - `NoCompression` - Disables GZip compression
- **keepFileOpen** - Disables GZip compression when configured to `false`. Default: `true`
- **archiveOldFileOnStartup** - Disables GZip compression when configured to `false`. Default: `true`

Also inherits all parameters from the standard [[File-Target]].

## Tools
Linux has the [zutils](https://www.nongnu.org/zutils/zutils.html) to make it easier to view / tail GZip compressed log-files:
| Tool | Description | Example |
|-------|--------------|----------|
| **zcat** | Decompresses and copies files to standard output. | `zcat <path_to_gzipped_log_file>` |
| **zgrep** | Decompresses and searches files for a regular expression. | `zgrep -i <path_to_gzipped_log_file>` |
| **zless** | Decompresses and view in pages. | `zless <path_to_gzipped_log_file>` |
| **zmore** | Decompresses and view in pages. | `zmore <path_to_gzipped_log_file>` |
| **ztest** | Tests integrity of compressed files. | `zcat <path_to_gzipped_log_file>` |