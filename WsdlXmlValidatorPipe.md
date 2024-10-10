<pre>					
&lt;WsdlXmlValidatorPipe name=&quot;WsdlXmlValidatorPipe&quot;
	allowPlainXml=&quot;true&quot;
	wsdl=&quot;path/to/wsdl.wsdl&quot;
	soapBody=&quot;roottag&quot;
	reasonSessionKey=&quot;errorMsg&quot;
	soapVersion=&quot;auto&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;InternalMessageError&quot;/&gt;
	&lt;Forward name=&quot;parserError&quot; path=&quot;InvalidXmlError&quot;/&gt;
	&lt;Forward name=&quot;outputFailure&quot; path=&quot;InvalidBackendSystemResponse&quot;/&gt;
	&lt;Forward name=&quot;success&quot; path=&quot;NextPipe&quot; /&gt;
&lt;/WsdlXmlValidatorPipe&gt;
</pre>