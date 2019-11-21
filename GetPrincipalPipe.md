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