The following is a simple example configuration for using the EchoPipe:

	<pipe name="Echo" className="nl.nn.adapterframework.pipes.EchoPipe">
		<forward name="success" path="READY"/>
	</pipe>