The following is a simple example configuration for using the SenderWrapperSender:

	<pipe name="SenderWrapper">
		<sender className="nl.nn.adapterframework.senders.SenderWrapper"
			getInputFromSessionKey="originalMessage">	
			<sender
				className="nl.nn.adapterframework.senders.EchoSender"
				>
			</sender>
		</sender>
		<forward name="success" path="EXIT"/>
	</pipe>

	<!-- Wrapper for senders, that allows to get input from a session variable, and to store output in a session variable. -->