The following is a simple example configuration for using the XmlWellFormedCheckerPipe:

	<XmlWellFormedCheckerInputValidator
		name="CheckInputIsXml">
		<forward name="success" path="InputIsXml"/>
		<forward name="failure" path="NotXml"/>
	</XmlWellFormedCheckerInputValidator>