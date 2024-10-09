<pre>			
&lt;ApiWsdlXmlInputValidatorPipe
	wsdl=&quot;/ApiWsdlGenerator/wsdl/HelloWorld.wsdl&quot; 
	soapBody=&quot;HelloWorld_Request&quot; 
	soapBodyNamespace=&quot;http://api.nn.nl/HelloWorld&quot; 
	outputSoapBody=&quot;HelloWorld_Response&quot; 
	throwException=&quot;true&quot; &gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot; /&gt;
&lt;/ApiWsdlXmlInputValidatorPipe/&gt;

</pre>