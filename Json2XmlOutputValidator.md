Validate against an XSD and transform to JSON

<pre>	
&lt;Json2XmlOutputValidator noNamespaceSchemaLocation=&quot;path/to/xsd.xsd&quot;
	root=&quot;GetEnvelopeResponse,GetEnvelopeError&quot;
	outputFormat=&quot;JSON&quot;&gt;
	&lt;forward name=&quot;failure&quot; path=&quot;NextPipe&quot; /&gt;
&lt;/Json2XmlOutputValidator&gt;
</pre>