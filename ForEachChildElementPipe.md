Iterate over an XML element. Each element found is processed by the senderpipes defined.
You can use a wide array of senders instead of the example IbisLocalSender.

Define used namespaceswith property namespaceDefs.
Leave out this property when your xml doesn't have namespaces.

<pre>	
&lt;ForEachChildElementPipe 
	name=&quot;UpdatePortimaInfoIterator&quot;
	collectResults=&quot;false&quot;
	removeNamespaces=&quot;false&quot;
	namespaceDefs=&quot;nsPrefix=http://www.namespace/1,nsPrefix2=http://www.namespace/2&quot;
	elementXPathExpression=&quot;nsPrefix1:Path/nsPrefix1:to/nsPrefix1:repeated/nsPrefix2:element&quot;&gt;
	&lt;IbisLocalSender
		javaListener=&quot;UpdatePortimaInfoIterator&quot;&gt;
		&lt;Param name=&quot;ParamName&quot; sessionKey=&quot;ParamName&quot; /&gt;	
	&lt;/IbisLocalSender&gt;
	&lt;Forward name=&quot;success&quot; 	path=&quot;NextPipe&quot; /&gt;
	&lt;Forward name=&quot;timeout&quot;     path=&quot;TimeOutHandling&quot; /&gt;
	&lt;Forward name=&quot;exception&quot;	path=&quot;ExceptionHandling&quot; /&gt;
&lt;/ForEachChildElementPipe&gt;	
</pre>