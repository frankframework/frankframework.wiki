The following is a simple example configuration for using the XmlSwitchPipe:

	<pipe name="switchMode" className="nl.nn.adapterframework.pipes.XmlSwitch"
		xpathExpression="request/@mode">
		<forward name="name" path="iterate_name" />
		<forward name="chain" path="iterate_chain" />
	</pipe>