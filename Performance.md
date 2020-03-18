NLog is written with performance in mind, and is optimized to have minimal impact on the actual code-execution. It can can easily handle 1.000.000 messages/sec, but if you use NLog in ways not intended, then you might not get the expected performance.

## Logger optimizations
When using the NLog Logger, then there are some things that affects optimal performance:

- Minimize the number of calls to `LogManager.GetLogger()` and `LogManager.GetCurrentClassLogger()` by using static readonly variables.
- Don't use `string.format` and string interpolation (Ex `$"Hello {world}"`) but pass the arguments to the log method. 
- Avoid having multiple threads writing to the same file, unless using the [AsyncWrapper](AsyncWrapper-target)
- If even the small overhead of NLog is too much, then consider using "Conditional logging", as described below.

### Deferring message-formatting

NLog has a strong focus on being able to defer the message-formatting. When using `<targets async="true">` or [[AsyncWrapper target]] then the formatting and writing can be done by a background-thread. The async message-formatting requires that all parameters are immutable. To ensure that they don't change after having called the Logger (Ex logging an object and disposing the object afterwards should not log a disposed object).

The NLog Logger (During the creation of LogEventInfo) checks whether all parameters are immutable / primitive. If one is complex-object, then message-formatting is not deferred. When having more than 5 parameters then it will skip the performance optimization, because checking the immutable state of the parameters has a cost.

### Conditional logging
In extreme cases logging could affect the performance of your application. There is a small overhead when writing a lot of log messages. 

If having a complex logging statement, then one can consider checking if LogLevel is enabled before executing it:

```c#
if (Logger.IsDebugEnabled)
    Logger.Debug(GenerateMassiveLogEvent());
```

Starting of NLog 4.0 it’s possible to only include the `Trace` and `Debug` call with a debug release. 
Instead of:

```c#
Logger.Trace("entering method {0}", methodname);
```

Use:

```c#
Logger.ConditionalTrace("entering method {0}", methodname);
```

This call will be removed by the .Net compiler if the DEBUG conditional compilation symbol is not set – default on a release build.

## InternalLogger overhead
NLog [[Internal Logging]] is very useful for troubleshooting. To be alerted about potential logging issues, then one can enable `internalLogLevel="Warn"` to get warnings and errors.

During troubleshooting sessions then one might use `internalLogLevel="Trace"`, but make sure to turn it off again when issue has been resolved. The InternalLogger is not written for performance, and will give a significant performance hit.

## Automatic Extension Loading
NLog will at initial startup scan for assemblies that contains extensions for NLog, this will automatically trigger loading of debugging symbols. This will be give the experience that NLog slows down the application startup.

#### Configure NLog to NOT scan for assemblies
Executing this statement before loading NLog Config or creating NLog Logger will skip assembly scan:
```c#
NLog.Config.ConfigurationItemFactory.Default = new NLog.Config.ConfigurationItemFactory(typeof(NLog.ILogger).GetTypeInfo().Assembly);
```

#### Configure Visual Studio to 'Enable Just My Code`
It is a checkbox in Visual Studio Options. See [Just my Code](https://docs.microsoft.com/en-us/visualstudio/debugger/just-my-code)

## File Logging Performance
Single process applications (in single AppDomain) can optimize performance by configuring the FileTarget attributes:
- _keepFileOpen_ = True
- _concurrentwrites_ = False

See also [FileTarget - Performance](../wiki/File-target#performance-tuning-options)

To avoid the blocking file write operation, then one can consider to wrap the FileTarget within a [AsyncWrapper](../wiki/AsyncWrapper-target) (Very important if using _keepFileOpen_ = False). This will also optimize the writing against the disk, as it will be done in batches. Be careful as the default behavior is to discard log operations if they come fast. It is recommended to set:

- _overflowAction_ = Block 
- _timeToSleepBetweenBatches_ = 0 (When using NLog 4.6 one can skip this as 1 ms has become default value)

This can be done for all registered targets by placing this as first element inside the `<targets>` section:

```xml
<default-wrapper xsi:type="AsyncWrapper" timeToSleepBetweenBatches="0" overflowAction="Block" />
```

When enabling async writing, then [Remember to Flush](../wiki/Tutorial#5-remember-to-flush) to ensure background threads have completed writing before application exit.