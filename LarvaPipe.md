<pre>	
&lt;LarvaPipe
	name=&quot;Larva&quot;
	writeToLog=&quot;true&quot;
	writeToSystemOut=&quot;true&quot;
	execute=&quot;IbisConsole&quot;
	storeResultInSessionKey=&quot;message&quot;
	logLevel=&quot;scenario failed&quot;&gt;
	&lt;forward name=&quot;success&quot; path=&quot;StoreSuccessState&quot; /&gt;
	&lt;forward name=&quot;failure&quot; path=&quot;StoreFailState&quot; /&gt;
&lt;/LarvaPipe&gt;
</pre>