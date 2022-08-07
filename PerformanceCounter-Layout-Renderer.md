Retrieve value from Windows Performance Counter.
   
> Platforms Supported: **Limited** Windows only and requires nuget-package [NLog.PerformanceCounter](https://www.nuget.org/packages/NLog.PerformanceCounter/) with NLog 5.0

## Configuration Syntax
```
${performancecounter:Category=String:Counter=PerformanceCounterType:Instance=String
                    :IncrementValue=Integer:MachineName:string
                     format=String:culture=Culture}
```
  
## Parameters

### Performance Counter Options
* **Counter** - Name of the performance counter. Required.
* **Category** - Name of the counter category. Required.
* **Instance** - Name of the performance counter instance. Optional.
  > NLog 4.6 will automatically use current process as Instance-Id when `Category` = "Process" (Supports multi-instance)
* **IncrementValue** Value to increment the counter. Default 1. Introduced in NLog 4.2
* **MachineName**  The name of the machine to read the performance counter from.

### Rendering Options
* **Format** - Format string for conversion from float to string.
  > Introduced with NLog v4.6

* **Culture** - Culture used for rendering. [`Culture`](Data-types)
  > Introduced with NLog v4.6