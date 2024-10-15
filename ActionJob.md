stop an adapter:

	<Scheduler>
		<ActionJob name="test"
						action="STOPADAPTER"
						configurationName="Example1b"
						adapterName ="Adapter1b"
						cronExpression="0 0/1 0 ? * * *">
		</ActionJob>
	</Scheduler>


start a receiver:

	<Scheduler>
		<ActionJob name="test"
						action="STARTRECEIVER"
						configurationName="Example1b"
						receiverName="Adapter1b"
						cronExpression="0 0/1 0 ? * * *">
		</ActionJob>
	</Scheduler>