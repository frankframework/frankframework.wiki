Logs parameters as name/value pairs
<pre>	
&lt;LogContextPipe name=&quot;logStart&quot;&gt;
	&lt;Param name=&quot;InstanceId&quot; value=&quot;${ec2.instance.id}&quot; defaultValue=&quot;notfound&quot;/&gt;
	&lt;Param name=&quot;ibis&quot; value=&quot;eform&quot;/&gt;
	&lt;Param name=&quot;service&quot; value=&quot;Configuration_GetParty_1&quot;/&gt;
	&lt;Param name=&quot;service_type&quot; value=&quot;SOAP&quot;/&gt;
	&lt;Forward name=&quot;exception&quot; path=&quot;SetRetryCount&quot;/&gt; 
&lt;/LogContextPipe&gt;
</pre>