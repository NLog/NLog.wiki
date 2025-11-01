Log text a Rich Text Box control in an existing or new form. 

> Platforms Supported: **All** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="RichTextBox"
          name="String"
          layout="Layout"
          height="Integer"
          autoScroll="Boolean"
          maxLines="Integer"
          showMinimized="Boolean"
          toolWindow="Boolean"
          controlName="Layout"
          formName="Layout"
          width="Integer"
          useDefaultRowColoringRules="Boolean">
    <word-coloring backgroundColor="String" fontColor="String" ignoreCase="Boolean"
                regex="String" style="Enum" text="String"
                wholeWords="Boolean"/><!-- repeated -->
    <row-coloring backgroundColor="String" condition="Condition" fontColor="String"
               style="Enum"/><!-- repeated -->
  </target>
</targets>
```
Read more about using the [[Configuration File]].

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Layout used to format log messages. Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`

### Form Options
* **height** - Initial height of the form with rich text box.  
  > This parameter is ignored when logging to existing form control.   

* **autoScroll** - Indicates whether scroll bar will be moved automatically to show most recent log entries.  

* **maxLines** - Maximum number of lines the rich text box will store (or 0 to disable this feature).  
  > After exceeding the maximum number, first line will be deleted.  

* **showMinimized** - Indicates whether the created form will be initially minimized.  
  > This parameter is ignored when logging to existing form control.  

* **toolWindow** - Indicates whether the created window will be a tool window. Default: True  
  > This parameter is ignored when logging to existing form control. Tool windows have thin border, and do not show up in the task bar.  

* **controlName** - Name of RichTextBox to which Nlog will write.
  > NLog v6 changed type from string to [[Layout]]

* **formName** - Name of the Form on which the control is located. If there is no open form of a specified name then NLog will create a new one.
  > NLog v6 changed type from string to [[Layout]]

* **width** - Initial width of the form with rich text box.  
  > This parameter is ignored when logging to existing form control.  

### Highlighting Options
* **wordColoringRules** - The word highlighting rules. Collection  
Each collection item is represented by \<word-coloring /> element with the following attributes:  
  * _backgroundColor_ - Background color. Names are identical with KnownColor enum extended with Empty value which means that background color won't be changed. Default: Empty
  * _fontColor_ - Font color. Names are identical with KnownColor enum extended with Empty value which means that font color won't be changed. Default: Empty
  * _ignoreCase_ - Indicates whether to ignore case when comparing texts. Boolean Default: False
  * _regex_ - Regular expression to be matched. You must specify either text or regex.
  * _style_ - Font style of matched text. Possible values are the same as in FontStyle enum in System.Drawing.
    Possible values:
    * Bold -
    * Italic -
    * Regular -
    * Strikeout -
    * Underline -

* **text** - Text to be matched. You must specify either text or regex.

* **wholeWords** - Indicates whether to match whole words only. Boolean Default: False

* **useDefaultRowColoringRules** - Indicates whether to use default coloring rules.Boolean Default: False

* **rowColoringRules** - The row coloring rules. Collection  
Each collection item is represented by \<row-coloring /> element with the following attributes:  
  * _backgroundColor_ - Background color. Names are identical with KnownColor enum extended with Empty value which means that background color won't be changed. Default: Empty
  * _fontColor_ - Font color. Names are identical with KnownColor enum extended with Empty value which means that font color won't be changed. Default: Empty
  * _ignoreCase_ - Indicates whether to ignore case when comparing texts. Boolean Default: False
  * _regex_ - Regular expression to be matched. You must specify either text or regex.
  * _style_ - Font style of matched text. Possible values are the same as in FontStyle enum in System.Drawing.  
    Possible values:
    * Bold -
    * Italic -
    * Regular -
    * Strikeout -
    * Underline -
    Possible values are the same as in FontStyle enum in System.Drawing

## Performance and application unresponsive
When application logging-thread writes to the RichTextBox, then it must post a message to the application message-pump, so the GUI-thread can update the RichTextBox. If the application logger-thread is very busy then it will fill up the application message-pump, and the entire application will hang or become unresponsive.

NLog.Windows.Forms ver 6.0.3 adds support for batch-writing, so instead of posting a message to application message-pump for each LogEvent, then it will post a batch of LogEvents. This requires that RichTextBox-Target is wrapped in [[AsyncWrapper-Target]] (Ex. `<targets async="true">`).

If the application logger-thread is so busy that batch-writing is not enough, then one can also use these options to throttle the [[AsyncWrapper-Target]]:
- `FullBatchSizeWriteLimit`= 1 (Ensure the background-writer-thread must reschedule before writing next batch)
- `TimeToSleepBetweenBatches` = 50 (How many milliseconds before background-writer-thread can reschedule)