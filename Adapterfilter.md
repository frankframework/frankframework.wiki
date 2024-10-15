	example:


<monitor name="Sender timeout" destinations="MONITOR_LOG">
		<trigger className="org.frankframework.monitoring.Alarm" eventCode="Sender Timeout" severity="CRITICAL" threshold="10" period="3600">
			<adapterfilter adapter="TransactionHandlingMandatory">
				<source>Pipe [Send transacted message to mandatory subadapter]</source>
			</adapterfilter>
			<adapterfilter adapter="TransactionHandlingMandatorySubAdapter">
				<source>Pipe [Continue if this call was transacted]</source>
			</adapterfilter>
		</trigger>
	</monitor>
