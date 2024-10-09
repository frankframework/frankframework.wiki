Transforms JSON to XML and validates against an XSD
<pre>
&lt;Json2XmlInputValidator
	schema=&quot;PatchAdvice/xsd/Advice.xsd&quot;
	inputFormatSessionKey=&quot;InputType&quot;
	root=&quot;Advice&quot;
	responseRoot=&quot;result,errors&quot;
	produceNamespacelessXml=&quot;true&quot;
	name=&quot;Validator&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;InvalidXml&quot; /&gt;
&lt;/Json2XmlInputValidator&gt;
</pre>

This version handles both the input and output
<pre>	
&lt;Json2XmlInputValidator
	schema=&quot;path/to/Advice.xsd&quot;
	inputFormatSessionKey=&quot;InputType&quot;
	root=&quot;RequestRoot&quot;
	responseRoot=&quot;ResponseRoot,errors&quot;
	produceNamespacelessXml=&quot;true&quot;
	name=&quot;Validator&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;NextPipe&quot; /&gt;
&lt;/Json2XmlInputValidator&gt;

</pre>