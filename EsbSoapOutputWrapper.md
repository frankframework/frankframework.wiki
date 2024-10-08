Wraps a message in a soapenvelop.The default wrapping is done according to the standards of the NN common message header.
If you want to implement your own standard, you can use property "soapHeaderStyleSheet" and point it to a xslt sheet of your own choosing.

<pre>	
&lt;EsbSoapInputWrapper
		cmhVersion=&quot;2&quot;
		addOutputNamespace=&quot;true&quot;
		useFixedValues=&quot;true&quot;&gt;
	&lt;Param name=&quot;destination&quot; value=&quot;QueueName&quot;/&gt;
	&lt;Param name=&quot;conversationId&quot; sessionKey=&quot;conversationId&quot;/&gt;
&lt;/EsbSoapInputWrapper&gt;
</pre>