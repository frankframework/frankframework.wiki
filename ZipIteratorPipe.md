<pre>			
&lt;ZipIteratorPipe name=&quot;ZipIteratorPipe&quot;
	  streamingContents=&quot;false&quot;
	  getInputFromSessionKey=&quot;returnedMessage&quot;&gt;
	&lt;sender className=&quot;org.frankframework.senders.FixedResultSender&quot;
			substituteVars=&quot;true&quot; returnString=&quot;%{zipdata}&quot;
			replaceFrom=&quot;%&quot; replaceTo=&quot;$&quot;/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot;/&gt;
&lt;/ZipIteratorPipe&gt;
</pre>
