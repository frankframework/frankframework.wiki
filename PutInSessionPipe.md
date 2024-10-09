The following is a simple example configuration for using the PutInSessionPipe:

	<pipe name="SetStartIndex"
		className="nl.nn.adapterframework.pipes.PutInSession"
		sessionKey="index" getInputFromFixedValue="0">
		<forward name="success" path="GetHeapSize" />
	</pipe>

Put multiple sessionkeys into the pipeline with parameters. Sessionkey name will be set to the parameter name.
<pre>	
&lt;PutInSessionPipe name=&quot;PutInSessionPipe&quot;&gt;
	&lt;Param name=&quot;Param1&quot; value=&quot;test&quot;/&gt;
	&lt;Param name=&quot;Param1&quot; value=&quot;test2&quot;/&gt;
	&lt;Forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/PutInSessionPipe&gt;
</pre>