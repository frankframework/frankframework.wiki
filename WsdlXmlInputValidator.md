Use the WsdlXmlInputValidator for both in and output 
<pre>					
&lt;WsdlXmlInputValidator
	wsdl=&quot;path/to/wsdl.wsdl&quot;
	soapBody=&quot;RequestBody&quot;
	soapHeader=&quot;MessageHeader&quot;
	outputSoapBody=&quot;ResponseBody&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;InternalMessageError&quot;/&gt;
	&lt;Forward name=&quot;parserError&quot; path=&quot;InvalidXmlError&quot;/&gt;
	&lt;Forward name=&quot;outputFailure&quot; path=&quot;InvalidBackendSystemResponse&quot;/&gt;
	&lt;Forward name=&quot;outputParserError&quot; path=&quot;InvalidBackendSystemResponse&quot;/&gt;
&lt;/WsdlXmlInputValidator&gt;
</pre>

Use the WsdlXmlInputValidator for just the input
<pre>	
&lt;WsdlXmlInputValidator
	wsdl=&quot;path/to/wsdl.wsdl&quot;
	soapHeader=&quot;MessageHeader&quot;
	soapVersion=&quot;auto&quot;
	soapBody=&quot;InputBody&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;RequestValidationFailure&quot;/&gt;
&lt;/WsdlXmlInputValidator&gt;
</pre>