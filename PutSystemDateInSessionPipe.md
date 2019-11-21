The following is a simple example configuration for using the PutSystemDateInSessionPipe:

	<pipe
		name="Generate timestamp"
		className="nl.nn.adapterframework.pipes.PutSystemDateInSession"
		sessionKey="timestamp"
		dateFormat="yyyyMMdd HH:mm:ss"
		>
		<forward name="success" path="NextPipe"/>
	</pipe>