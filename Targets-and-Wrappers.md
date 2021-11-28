## Description
Targets are used for writing to the wanted output-destination. NLog has two kinds of targets; those that actual write, and `Wrapper` targets that handles routing behavior for LogEvents.

`Wrapper` targets can provide [AsyncWrapper](AsyncWrapper-target), [FallbackGroup](FallbackGroup-target), [RetryingWrapper](RetryingWrapper-target), etc.

See available [NLog Config Targets](https://nlog-project.org/config/?tab=targets). And it is also possible to create own custom targets. For more information, see: [[Extending NLog]]

[Nuget Packages from NLog](https://github.com/NLog/NLog/blob/dev/packages-and-status.md)