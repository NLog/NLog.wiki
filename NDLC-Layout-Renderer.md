Nested Diagnostics Logical Context - An Async-Local structure that keeps a stack of strings and provides methods to output them in layouts. It is the async version of [[NDC Layout Renderer|NDC-Layout-Renderer]]

It enables one to assign a scope-name, so all logger-events created within the scoped logical context, can automatically capture the scope-name without needing to specify it with each LogEvent. (Similar to "Thread Context" in Log4j)

> Platforms Supported: **Limited** (Not supported on Silverlight)

> Introduced in NLog 4.4.1

See also [NLog Context](Context).

## Configuration Syntax
```
${ndlc:bottomFrames=Integer:topFrames=Integer:separator=String}
```

## Parameters
### Rendering Options
* **bottomFrames** - Number of bottom stack frames to be rendered. `-1` is no limit. `Integer`. Default `-1`.
* **topFrames** - Number of top stack frames to be rendered. `-1` is no limit. `Integer`.  Default `-1`
* **separator** - Separator to be used for concatenating nested diagnostics context output. `string`. Default ` ` (space)

## Examples

```c#
using (NLog.NestedDiagnosticsLogicalContext.Push("Outer Scope"))
{
   Logger.Info("Hello Outer");
   await InnerOperationAsync();
}

static async Task InnerOperationAsync()
{
    using (NLog.NestedDiagnosticsLogicalContext.Push("Inner Scope"))
    {
        Logger.Info("Hello Inner");
        await Task.Yield();
    }
}
```