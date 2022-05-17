```
<inputWrapper className="nl.nn.adapterframework.extensions.esb.EsbSoapWrapperPipe"
	mode="i2t" addOutputNamespace="true">
	<param name="destination" value="${destination.ComposeAndProduceDocument}" />
</inputWrapper>
```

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