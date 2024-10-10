a simple example
<pre>			
&lt;XmlIfPipe name=&quot;XmlIfPipe&quot; xpathExpression=&quot;/*/Result/Status=&apos;OK&apos;&quot;&gt;
	&lt;Forward name=&quot;then&quot; path=&quot;NextPipe1&quot;/&gt;
	&lt;Forward name=&quot;else&quot; path=&quot;NextPipe2&quot;/&gt;
&lt;/XmlIfPipe&gt;
</pre>

The input for the xmlifpipe usually needs to be an xml statement. You can however also test against a string value by using a parameter.
<pre>	
&lt;XmlIfPipe 
	getInputFromSessionKey="&lt;dummyXML/&gt;"
	name=&quot;CheckParamValue&quot;
	xpathExpression=&quot;$EnvironmentVariable=&apos;Single&apos;&quot;
	thenForwardName=&quot;NextPipe1&quot;
	elseForwardName=&quot;NextPipe2&quot;&gt;
	&lt;Param name=&quot;EnvironmentVariable&quot; value=&quot;${Resource/Environment}&quot; /&gt;
&lt;/XmlIfPipe&gt;
</pre>

Example using regex:
<pre>	
&lt;XmlIfPipe name=&quot;CheckHTTPStatusCode&quot; getInputFromSessionKey=&quot;ResultCode&quot; preserveInput=&quot;true&quot; regex=&quot;[2,3]\d{2}&quot;&gt;
	&lt;forward name=&quot;then&quot; path=&quot;NextPipe1&quot;/&gt;
	&lt;forward name=&quot;else&quot; path=&quot;NextPipe1&quot;/&gt;
&lt;/XmlIfPipe&gt;
</pre>

Complicated Example:
<pre>	
&lt;XmlIfPipe 
	name=&quot;XmlIfPipe&quot;
	getInputFromSessionKey=&quot;&amp;lt;dummyXML/&amp;gt;&quot;
	xpathExpression=&quot;$ResultParam=&apos;true&apos;&quot;
	thenForwardName=&quot;NextPipe1&quot;
	elseForwardName=&quot;NextPipe2&quot;&gt;
	&lt;Param name=&quot;ResultParam&quot; xpathExpression=&quot;if(concat($Param1,$Param2) = $Param3) then &apos;true&apos; else &apos;false&apos;&quot;&gt;
		&lt;Param name=&quot;Param1&quot; sessionKey=&quot;orgId&quot;/&gt;
		&lt;Param name=&quot;Param2&quot; sessionKey=&quot;beans&quot; xpathExpression=&quot;/beans&quot;  type=&quot;DOMDOC&quot;/&gt;
		&lt;Param name=&quot;Param3&quot; value=&quot;${fixedvalue}&quot;/&gt;
	&lt;/Param&gt;
&lt;/XmlIfPipe&gt;
</pre>