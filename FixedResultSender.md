The following is a simple example configuration for using the FixedResultSender:

	<SenderPipe name="HelloUniverse">
		<FixedResultSender
			returnString="Hello, Universe!"/>
		<Forward name="success" path="EXIT" />
	</SenderPipe>