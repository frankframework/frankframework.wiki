

<monitoring>
	<monitor name="Message in Error" type="FUNCTIONAL" destinations="MONITOR_LOG">
		<trigger className="org.frankframework.monitoring.Alarm" severity="WARNING">
			<event>Receiver Moved Message to ErrorStorage</event>
		</trigger>
		<trigger className="org.frankframework.monitoring.Clearing" severity="WARNING">
			<event>Receiver Moved Message to ErrorStorage</event>
		</trigger>
	</monitor>
</monitoring>
