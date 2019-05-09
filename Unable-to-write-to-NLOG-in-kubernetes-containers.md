      <targets>
        <target xsi:type="File" name="ApplicationLog" fileName="/logs/application-${date:format=yyyyMMdd}.log"
                layout="${longdate} ${message} ${exception:format=tostring}" archiveEvery="Day" maxArchiveFiles="14" concurrentWrites="true" keepFileOpen="false" />
        <target xsi:type="File" name="RequestLog" fileName="/logs/requests-${date:format=yyyyMMdd}.log"
                layout="${message}" archiveEvery="Day" maxArchiveFiles="14" concurrentWrites="true" keepFileOpen="false" />
      </targets>
      <rules>
        <logger name="*" minlevel="Trace" writeTo="ApplicationLog" final="true" />
        <logger name="RequestLogger" minlevel="Trace" writeTo="RequestLog" final="true" />
      </rules>

Above is my nlog config, this creates log file in the linux container mounted path. Im using kubernetes persistent volume.
As soon as it starts writing application hangs.

