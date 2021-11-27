The default layout is a (plain) text layout.

> Platforms Supported: **All**

The default has four layout renderers and is separated by a `|`

Default:

    ${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}

Note: in code this is also called the `SimpleLayout`. This layout is not meant to be built explicitly, instead assign a string, e.g. `Layout l = "${longdate}|${level}|${logger}|${message}"`

All layouts could be found here: https://nlog-project.org/config/?tab=layouts