The following is a simple example configuration for using the Text2XmlPipe:

	<pipe
		name="Text2Xml"
		className="nl.nn.adapterframework.pipes.Text2XmlPipe"
		includeXmlDeclaration="false"
		xmlTag="tests"
		splitLines="true"
		>
		<forward name="success" path="RenameElementLineToTest"/>
	</pipe>