The following is a simple example configuration for using the JsonPipe:

	<pipe name="xml2json" className="nl.nn.adapterframework.pipes.JsonPipe"
		direction="xml2json" storeResultInSessionKey="json">
		<forward name="success" path="send" />
	</pipe>