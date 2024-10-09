The following is a simple example configuration for using the GetPrincipalPipe:

<pre>	
&lt;GetPrincipalPipe
	name=&quot;FindPrincipal&quot;
	storeResultInSessionKey=&quot;principal&quot;
	preserveInput=&quot;true&quot;&gt;
	&lt;forward name=&quot;success&quot;	path=&quot;NextPipe&quot; /&gt;
&lt;/GetPrincipalPipe&gt;
</pre>