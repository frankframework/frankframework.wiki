<pre>			
&lt;XmlValidatorPipe name=&quot;XmlValidatorPipe&quot;
	noNamespaceSchemaLocation=&quot;path/to/xsd&quot;
	root=&quot;roottag&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;SoapFault&quot;/&gt;
	&lt;Forward name=&quot;parserError&quot; path=&quot;InvalidXmlError&quot;/&gt;
	&lt;Forward name=&quot;outputFailure&quot; path=&quot;InvalidBackendSystemResponse&quot;/&gt;
	&lt;Forward name=&quot;success&quot; path=&quot;CreateIntermediateTransformResponse&quot; /&gt;
&lt;/XmlValid