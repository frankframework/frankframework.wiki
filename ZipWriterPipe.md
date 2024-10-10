<pre>
&lt;ZipWriterPipe
	name=&quot;ZipWriterPipe&quot;
	action=&quot;open&quot;
	backwardsCompatibility=&quot;true&quot;&gt;
	&lt;param name=&quot;filename&quot; /&gt; &lt;!-- Get name from previous pipe --&gt;
	&lt;forward name=&quot;success&quot; path=&quot;Iterate over a zip file and add the content to a new zip archive&quot;/&gt;
&lt;/ZipWriterPipe&gt;
&lt;ZipIteratorPipe
	name=&quot;Iterate over a zip file and add the content to a new zip archive&quot;
	getInputFromSessionKey=&quot;stream&quot;&gt;
	&lt;sender className=&quot;org.frankframework.senders.IbisLocalSender&quot; javaListener=&quot;ibis4test-RecreateZip&quot; &gt;
		&lt;param name=&quot;zipdata&quot; sessionKey=&quot;zipdata&quot; /&gt;
		&lt;param name=&quot;zipwriterhandle&quot; sessionKey=&quot;zipwriterhandle&quot; /&gt;
	&lt;/sender&gt;
	&lt;forward name=&quot;success&quot; path=&quot;ReCreateZip4&quot;/&gt;
&lt;/ZipIteratorPipe&gt;
&lt;ZipWriterPipe
	name=&quot;ReCreateZip4&quot;
	action=&quot;close&quot;
	backwardsCompatibility=&quot;true&quot;&gt;
	&lt;forward name=&quot;success&quot; path=&quot;READY&quot;/&gt;
&lt;/ZipWriterPipe&gt;
</pre>