### Example config for Splunk:
* You have to authorize against splunk see header attribute
* Your content must be wrapped in `<parameter name="event">`

```xml
<target xsi:type="WebService"
         name="Splunk"
         url="http(s)://SPLUNKSERVER/services/collector/event"
         protocol="JsonPost"
         encoding="utf-8"
         preAuthenticate="true">
      <header name='Authorization' layout='Splunk YOURTOKEN' />
<!-- 
OR from config
<header name='Authorization' layout='Splunk ${configsetting:name=Splunk.Token}' />
-->
      <parameter name='sourcetype' layout='_json'/> 
      <parameter name="event">
        <layout xsi:type="JsonLayout">        
          <attribute name="Exception" encode="false" layout="${exception:format=@}" />       
          <attribute name="Logger" layout="${logger}" />
          <attribute name="Level" layout="${level}"/>
          <attribute name="Date" layout="${longdate}"/>
        </layout>
      </parameter>    
    </target>
```

### Alternative TCP/UDP config for Splunk
Setup Splunk Input:
- From the Splunk `Settings`, select `Data Inputs`
- Click `Add new` for TCP (or UDP)
- Configure the TCP (or UDP) port to use
- On the page `Input Settings` you can (optionally) specify various things about the data you are going to be sending. There are two particularly useful settings here, the `sourcetype` and `index`
- Click Review and then Submit

Setup NLog Network Target:

```xml
<target xsi:type="Network"
         name="Splunk"
         address="tcp://<splunk-address>:<splunk-port>"
         newLine="true"
         layout="${level}|${logger}|${message}|{exception:format=tostring}">
</target>
```

Splunk HTTP EndPoint Collector (HEC) can also be reached by using [NLog.Targets.HttpClient](https://www.nuget.org/packages/NLog.Targets.HttpClient/) together with the [[SplunkLayout]] (Supports batching and compression)

Splunk also supports SYSLOG format for TCP/UDP, so maybe try out [[Syslog Target]]

Notice that UDP-protocol has restrictions for log-message size, so they can become discarded.