		<XsltPipe name="doXslt" xpathExpression="concat($BooleanParameter,$NumberParameter,$DateParameter)"
			getInputFromFixedValue="&lt;dummyXML/&gt;">
			<BooleanParam name="BooleanParameter" value="true" />
			<NumberParam  name="NumberParameter"  value="2"/>
			<DateParam   name="DateParameter"   pattern="{now}"/>
		</XsltPipe>

For more information on parameters look here:

https://frankdoc.frankframework.org/#/Parameters/Parameter