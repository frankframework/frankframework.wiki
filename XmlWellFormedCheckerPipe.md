The following is a simple example configuration for using the XmlWellFormedCheckerPipe:

	<XmlWellFormedCheckerPipe
		name="CheckInputIsXml">
		<Forward name="success" path="InputIsXml"/>
		<Forward name="failure" path="NotXml"/>
	</XmlWellFormedCheckerPipe>