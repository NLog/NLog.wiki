Current date and time. 

> Platforms Supported: **All** 

## Configuration Syntax
```
${date:universalTime=Boolean:format=String:culture=Culture}
```

## Parameters
### Rendering Options
* **universalTime** - Indicates whether to output UTC time instead of local time.Boolean Default: False
* **format** - Date format. Can be any argument accepted by DateTime.ToString(format).
   > Note that colons need to escaped with a backslash. \
     Example: `${date:format=yyyy-MM-dd HH\:mm\:ss.fff}` -> 'DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff")' -> "2000-01-01 00:00:00.000" 

   > Note that backslashes, that shall be passed through, also need to be escaped.\
     Example: `${date:format=\\Yyyyy\\MMM\\Ddd \\hHH\\mmm\\sss}` -> 'DateTime.Now.ToString(@"\Yyyyy\MMM\Ddd \hHH\mmm\sss")' -> "Y2000M01D01 h00m00s00"
* **culture** - Culture used for rendering.Culture