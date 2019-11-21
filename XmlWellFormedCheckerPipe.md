The following is a simple example configuration for using the XmlWellFormedCheckerPipe:

	<pipe
		name="CheckInputIsXml"
		className="nl.nn.adapterframework.pipes.XmlWellFormedChecker"
		>
		<forward name="success" path="InputIsXml"/>
		<forward name="failure" path="NotXml"/>
	</pipe>