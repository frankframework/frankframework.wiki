The following is a simple example configuration for using the ForEachChildElementPipe:

	<pipe
		name="HelloWorlds"
		className="nl.nn.adapterframework.pipes.ForEachChildElementPipe"
		elementXPathExpression="/tests/test"
		>
		<sender
			className="nl.nn.adapterframework.senders.IbisLocalSender"
			javaListener="HelloWorld"
		/>
		<forward name="success" path="EXIT"/>
	</pipe>
	
	<!--  Calls the HelloWorld adapter for every /tests/test element -->