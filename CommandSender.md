a simple example
<pre>			
&lt;pipe
	name=&quot;Call Sender&quot;
	className=&quot;org.frankframework.pipes.SenderPipe&quot;
	&gt;
	&lt;sender
		className=&quot;org.frankframework.senders.CommandSender&quot;
		command=&quot;echo hello&quot;
	/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;READY&quot;/&gt;
&lt;/pipe&gt;
</pre>