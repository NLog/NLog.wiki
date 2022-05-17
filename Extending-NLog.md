The following article has related news post: [Extending NLog is... easy!](https://nlog-project.org/2015/06/30/extending-nlog-is-easy.html)

If one needs to capture additional context for target output, then one can create own [custom NLog LayoutRenderer](How-to-write-a-custom-layout-renderer). But usually most people will just make use of [NLog LogEvent Properties](Context) for providing custom context. Ensure also to check the [official list of layoutrenderers](https://nlog-project.org/config/?tab=layout-renderers).

If one needs to redirect output to a different output target destination, then one can create own [custom NLog Target](How to write a custom target). But usually most people will just make use of [NLog Network-Target](Network-target) or [NLog WebService-Target](WebService-target) and override the NLog Layout to match the payload format. Ensure also to check the [official list of targets](https://nlog-project.org/config/?tab=targets).

## Write Extensions
- [[How to write a custom target]]
- [[How to write a custom layout renderer]]
- [Writing custom conditions](When-Filter#extensibility)
- [[Properties constraints for custom extensions]]
- [[Custom extension of Logger interface]]

## Register Extensions

- [[Register your custom component]]