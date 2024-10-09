Use to test if an authalias is correctly filled	
<pre>	
&lt;CredentialCheckingPipe name=&quot;testalias&quot;
	targetUserid=&quot;testUser&quot; 
	targetPassword=&quot;testPassword&quot; 
	authAlias=&quot;${test.alias}&quot;
	defaultUserid=&quot;fakeDefaultUsername&quot; 
	defaultPassword=&quot;fakeDefaultPassword&quot;&gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot; /&gt;
&lt;/CredentialCheckingPipe&gt;
</pre>