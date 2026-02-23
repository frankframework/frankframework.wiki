Unwrap a message
``` xml
<EsbSoapWrapperPipe direction="UNWRAP" 
	 removeOutputNamespaces="true"
	 storeResultInSessionKey="originalMessage">
</EsbSoapWrapperPipe>
```
Wraps a message in a soapenvelop.The default wrapping is done according to the standards of the NN common message header.
If you want to implement your own standard, you can use property "soapHeaderStyleSheet" and point it to a xslt sheet of your own choosing.

``` xml	
<EsbSoapWrapperPipe cmhVersion="2"
		addOutputNamespace="true"
		useFixedValues="true">
	<Param name="destination" value="QueueName"/>
	<Param name="conversationId" sessionKey="conversationId"/>
</EsbSoapWrapperPipe>
```

When trying to use the EsbSoapWrapper as a pipe and not as a inputwrapper the default for making an soapHeaderSessionKey is false.
This can lead to not having for example a correlationID in the soapheader.
The following code snipped show a pipe in which it is turned on:

``` xml
<EsbSoapWrapperPipe name="inputWrapper"
    soapHeaderSessionKey="soapHeader"
    mode="i2t" 
    direction="unwrap" 
    removeOutputNamespaces="true">
</EsbSoapWrapperPipe>
```