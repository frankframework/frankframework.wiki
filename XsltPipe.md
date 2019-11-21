	<pipe
		name="TransformXml"
		className="nl.nn.adapterframework.pipes.XsltPipe"
		styleSheetName="HelloWorlds/xsl/TransformationStyleSheet.xsl"
		>
		<forward name="success" path="NextPipe"/>
	</pipe>