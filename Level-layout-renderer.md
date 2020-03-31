The [log level](Log-Levels). 

> Platforms Supported: **All**

## Configuration Syntax
```
${level:format=Ordinal}
```
Alternatively, add padding to align the message.
```
${pad:padding=5:inner=${level:uppercase=true}}
```
Alternatively, truncate to align the message:
```
${level:uppercase=true:truncate=3}
```

## Parameters
* **format** - Output format of the level. Introduced in 4.4.6 Default: Name  
  Possible values:
  * _Name_ - Render the standard level name.
    > Introduced in NLog 4.4.6
  * _FullName_ - Render the full level name (Expands "Info" and "Warn")
    > Introduced in NLog 4.7
  * _FirstCharacter_ - Render the first character of the level.
    > Introduced in NLog 4.4.6
  * _Ordinal_ - Render the ordinal (aka number) for the level.
    > Introduced in NLog 4.4.6

  | Name  | FullName | FirstCharacter | Ordinal |
  | ----- | -------- | -------------- | ------- |
  | Trace | Trace    | T              | 0
  | Debug | Debug    | D              | 1
  | Info  | Information | I           | 2
  | Warn  | Warning  | W              | 3
  | Error | Error    | E              | 4
  | Fatal | Fatal    | F              | 5
  | Off   | Off      | O              | 6

## Examples
### Basic
Configuration:
```
${level}
```
Code:
```
logger.Debug("Test Message")
```
Result:
```
Debug
```

### Format
Configuration:
```
${level:format=FirstCharacter}
```
Code:
```
logger.Debug("Test Message")
```
Result:
```
D
```