<pre>	
	&lt;SizePipe name=&quot;GetFileSize&quot;
		getInputFromSessionKey=&quot;file&quot;
		storeResultInSessionKey=&quot;filesize&quot;&gt;
		&lt;forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
		&lt;forward name=&quot;error&quot; path=&quot;NextPipe&quot;/&gt;
	&lt;/SizePipe&gt;
</pre>