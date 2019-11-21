The following is a simple example configuration for using the FixedResultSender:

	<pipe name="HelloUniverse"
		className="nl.nn.adapterframework.pipes.GenericMessageSendingPipe">
		<sender className="nl.nn.adapterframework.senders.FixedResultSender"
			returnString="Hello, Universe!" />
		<forward name="success" path="EXIT" />
	</pipe>