	<Monitor name="Message in Error" type="FUNCTIONAL" destinations="MONITOR_LOG">
		<AlarmTrigger  severity="WARNING">
			<Event>Receiver Moved Message to ErrorStorage</Event>
		</Trigger>
		<ClearingTrigger  severity="WARNING">
			<Event>Receiver Moved Message to ErrorStorage</Event>
		</Trigger>
	</Monitor>