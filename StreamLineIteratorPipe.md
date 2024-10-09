Reads from a stream, sends each line to a sender

<pre>					
&lt;FixedResultPipe name=&quot;Read input CSV file&quot; &gt;
	&lt;param name=&quot;filename&quot; sessionKey=&quot;filePathName&quot;/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;Process each Line&quot; /&gt;
&lt;/FixedResultPipe&gt;

&lt;StreamLineIteratorPipe collectResults=&quot;false&quot; ignoreExceptions=&quot;true&quot; name=&quot;StreamLineIteratorPipe&quot;&gt;
		&lt;sender className=&quot;org.frankframework.senders.IbisLocalSender&quot; javaListener=&quot;listenername&quot;/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;READY&quot;/&gt;
&lt;/StreamLineIteratorPipe&gt;
</pre>
