```
<pipe name="WriteToLog"
		className="nl.nn.adapterframework.pipes.GenericMessageSendingPipe">
		sender className="nl.nn.adapterframework.senders.LogSender"
		logCategory="IDLog"
                logLevel="WARN"
     />
		<forward name="success" path="READY" />
</pipe>
```