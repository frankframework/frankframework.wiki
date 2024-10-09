Better have a good reason to use this and not EsbJmsSender
<pre>	
&lt;pipe name=&quot;sendTibcoMessage&quot;
	className=&quot;nl.nn.adapterframework.extensions.tibco.SendTibcoMessage&quot;	&gt;
	&lt;param name=&quot;url&quot; sessionKey=&quot;esbInfo&quot; xpathExpression=&quot;esbInfo/provUrl&quot; /&gt;
	&lt;param name=&quot;authAlias&quot; sessionKey=&quot;esbInfo&quot; xpathExpression=&quot;esbInfo/authAlias&quot; /&gt;
	&lt;param name=&quot;messageProtocol&quot; sessionKey=&quot;esbInfo&quot;
		xpathExpression=&quot;esbInfo/messageProtocol&quot; /&gt;
	&lt;param name=&quot;queueName&quot; sessionKey=&quot;originalMessage&quot;
		xpathExpression=&quot;Request/QueueDestination&quot; /&gt;
	&lt;param name=&quot;replyTimeout&quot; sessionKey=&quot;originalMessage&quot;
		xpathExpression=&quot;Request/Timeout&quot; /&gt;
	&lt;param name=&quot;soapAction&quot; sessionKey=&quot;originalMessage&quot;
		xpathExpression=&quot;Request/SoapAction&quot; /&gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot; /&gt;
&lt;/pipe&gt;
</pre>