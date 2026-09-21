The following is a simple example configuration for using the Text2XmlPipe:

	<Text2XmlPipe
		name="Text2Xml"

		includeXmlDeclaration="false"
		xmlTag="tests"
		splitLines="true">
		<Forward name="success" path="RenameElementLineToTest"/>
	</Text2XmlPipe>