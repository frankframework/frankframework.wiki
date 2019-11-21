The following is a simple example configuration for using the PutInSessionPipe:

	<pipe name="SetStartIndex"
		className="nl.nn.adapterframework.pipes.PutInSession"
		sessionKey="index" getInputFromFixedValue="0">
		<forward name="success" path="GetHeapSize" />
	</pipe>