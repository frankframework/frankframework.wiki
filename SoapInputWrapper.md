for an Adapter, unwrap

<pre>					
&lt;EsbSoapInputWrapper
	direction=&quot;UNWRAP&quot; 
	removeOutputNamespaces=&quot;true&quot;
	storeResultInSessionKey=&quot;originalMessage&quot;&gt;
&lt;/EsbSoapInputWrapper&gt;
</pre>

for a sender, wrap
<pre>					
&lt;EsbSoapInputWrapper
		cmhVersion=&quot;1&quot;
		addOutputNamespace=&quot;true&q
uot;&gt;
	&lt;Param name=&quot;destination&quot; value=&quot;${FindBusinessPartner_3.queue}&quot;/&gt;
	&lt;Param name=&quot;conversationId&quot; sessionKey=&quot;conversationId&quot;/&gt;
&lt;/EsbSoapInputWrapper&gt;
</pre>