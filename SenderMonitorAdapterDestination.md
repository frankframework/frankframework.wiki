
<monitoring active="${monitoring.enabled}">
	<destination name="MONITOR_LOG" className="org.frankframework.monitoring.SenderMonitorAdapter">
		<sender className="org.frankframework.senders.LogSender" logCategory="monitoring"/>
	</destination>
</monitoring>