The following is a simple example configuration for using the IbisLocalSender:

	<pipe
		name="Call ExceptionPipe"
		className="nl.nn.adapterframework.pipes.GenericMessageSendingPipe"
		>
		<sender
			className="nl.nn.adapterframework.senders.IbisLocalSender"
			javaListener="ExceptionPipe"
		/>
		<forward name="success" path="Echo"/>
		<forward name="exception" path="Echo"/>			
	</pipe>

	<!-- The sender is used to call and execute the adapter called ExceptionPipe -->