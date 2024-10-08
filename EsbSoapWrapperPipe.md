Unwrap a message

<pre>			
&lt;EsbSoapWrapperPipe
	direction=&quot;UNWRAP&quot; 
	removeOutputNamespaces=&quot;true&quot;
	storeResultInSessionKey=&quot;originalMessage&quot;&gt;
&lt;/EsbSoapWrapperPipe&gt;
</pre>

Wraps a message in a soapenvelop.The default wrapping is done according to the standards of the NN common message header.
If you want to implement your own standard, you can use property "soapHeaderStyleSheet" and point it to a xslt sheet of your own choosing.

<pre>	
&lt;EsbSoapWrapperPipe
		cmhVersion=&quot;2&quot;
		addOutputNamespace=&quot;true&quot;
		useFixedValues=&quot;true&quot;&gt;
	&lt;Param name=&quot;destination&quot; value=&quot;QueueName&quot;/&gt;
	&lt;Param name=&quot;conversationId&quot; sessionKey=&quot;conversationId&quot;/&gt;
&lt;/EsbSoapWrapperPipe&gt;
</pre>

When trying to use the EsbSoapWrapper as a pipe and not as a inputwrapper the default for making an soapHeaderSessionKey is false.
This can lead to not having for example a correlationID in the soapheader.
The following code snipped show a pipe in which it is turned on:

```
<pipe
   className="nl.nn.adapterframework.extensions.esb.EsbSoapWrapperPipe"
   name="inputWrapper"
   soapHeaderSessionKey="soapHeader"
   mode="i2t" direction="unwrap" removeOutputNamespaces="true">
</pipe>
```