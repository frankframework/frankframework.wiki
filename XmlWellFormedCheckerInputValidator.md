The following is a simple example configuration for using the XmlWellFormedCheckerPipe:

	<XmlWellFormedCheckerInputValidator
		name="CheckInputIsXml">
		<Forward name="success" path="InputIsXml"/>
		<Forward name="failure" path="NotXml"/>
	</XmlWellFormedCheckerInputValidator>