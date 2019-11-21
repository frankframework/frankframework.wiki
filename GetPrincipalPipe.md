The following is a simple example configuration for using the GetPrincipalPipe:

	<pipe
		name="FindPrincipal"
		className="nl.nn.adapterframework.pipes.GetPrincipalPipe"
		storeResultInSessionKey="principal"
		preserveInput="true"
	>
		<forward
			name="success"
			path="StoreInputInfoInSession" />
	</pipe>