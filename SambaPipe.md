Access a samba share


<pre>	
&lt;Samba2Pipe name=&quot;Samba2Pipe&quot;
	action=&quot;write&quot;
	authType=&quot;NTLM&quot;
	username=&quot;test&quot;
	password=&quot;test&quot;
	domain=&quot;localhost&quot;
	share=&quot;in&quot; &gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot;/&gt;
&lt;/Samba2Pipe&gt;
</pre>	

