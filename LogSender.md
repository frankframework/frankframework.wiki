```
<SenderPipe name="WriteToLog">
		<LogSender
		logCategory="IDLog"
                logLevel="WARN"/>
		<Forward name="success" path="READY" />
</SenderPipe>
```
```
			<SenderPipe name="WriteToLogReceived">
				<LogSender
					logCategory="MSG"
					logLevel="INFO"/>
					<Forward name="success" path="READY" />
			</SenderPipe>
```
You can use a custom log, but you have to add the log to log4j4ibis.xml file


