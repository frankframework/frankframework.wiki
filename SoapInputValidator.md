Validates both in and output for the adapter
<pre>			
&lt;SoapInputValidator
	schemaLocation=&quot;namespace path/to/xsd.xsd&quot;
	soapBody=&quot;requestroottag&quot;
	soapHeader=&quot;MessageHeader&quot;
	soapVersion=&quot;auto&quot;
	outputSoapBody=&quot;responseroottag,Fault&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/SoapInputValidator&gt;
</pre>

Validates input
<pre>	
&lt;EsbSoapInputValidator
	schemaLocation=&quot;namespace path/to/xsd.xsd&quot;
	soapBody=&quot;roottag&quot;
	cmhVersion=&quot;2&quot;&gt;
	&lt;Forward name=&quot;failure&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/EsbSoapInputValidator&gt;	
</pre>