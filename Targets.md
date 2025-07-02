## Use
Targets are used to display, store, or pass log messages to another destination. There are two kinds of target:
 1. Targets that writes the LogEvents
 2. 'Wrapper' Targets that apply additional logic before writing to wrapped Target. Logic can be filtering / batching / retry-on-error / etc.

## Available Targets

List of NLog targets can found here: https://nlog-project.org/config/?tab=targets

[Nuget Packages from NLog](https://github.com/NLog/NLog/blob/dev/packages-and-status.md)

## Writing your own target
NLog can be extended with custom new targets. For more information, see: [[Extending NLog|Extending-NLog]]
