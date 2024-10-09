<pre>	
&lt;GetTibcoQueuesPipe
	name=&quot;getTibcoQueues&quot;
	skipTemporaryQueues=&quot;true&quot;
	throwException=&quot;false&quot;
	hideMessage=&quot;${getTibcoQueues.hideMessage}&quot;
	timeout=&quot;${getTibcoQueues.timeout}&quot;
	queueRegex=&quot;^(ESB|P2P)\..*&quot;
	emsPropertiesFile=&quot;${jndi.properties.path}&quot;&gt;
	&lt;param name=&quot;url&quot; xpathExpression=&quot;esbInfo/provUrl&quot; /&gt;
	&lt;param name=&quot;authAlias&quot; xpathExpression=&quot;esbInfo/authAlias&quot; /&gt;
	&lt;param name=&quot;queueName&quot; sessionKey=&quot;queueName&quot; /&gt;
	&lt;param name=&quot;queueItem&quot; sessionKey=&quot;queueItem&quot; /&gt;
	&lt;param name=&quot;showAge&quot; sessionKey=&quot;showAge&quot; /&gt;
	&lt;param name=&quot;countOnly&quot; sessionKey=&quot;countOnly&quot; /&gt;
	&lt;param name=&quot;timeout&quot; sessionKey=&quot;timeout&quot; /&gt;
	&lt;param name=&quot;ldapUrl&quot; value=&quot;${ldap.url}&quot; /&gt;
	&lt;param name=&quot;infoOnly&quot; sessionKey=&quot;infoOnly&quot; /&gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot; /&gt;
&lt;/GetTibcoQueuesPipe&gt;
</pre>