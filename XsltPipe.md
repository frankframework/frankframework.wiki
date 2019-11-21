The following is a simple example configuration for using the XsltPipe:

	<pipe
		name="TransformXml"
		className="nl.nn.adapterframework.pipes.XsltPipe"
		styleSheetName="HelloWorlds/xsl/TransformationStyleSheet.xsl"
		>
		<forward name="success" path="NextPipe"/>
	</pipe>