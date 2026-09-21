<pre>
&lt;FixedResultSender name=&quot;ZipIteratorPipe&quot;
	  streamingContents=&quot;false&quot;
	  getInputFromSessionKey=&quot;returnedMessage&quot;&gt;
	&lt;sender
			substituteVars=&quot;true&quot; returnString=&quot;%{zipdata}&quot;
			replaceFrom=&quot;%&quot; replaceTo=&quot;$&quot;/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot;/&gt;
&lt;/ZipIteratorPipe&gt;
</pre>
