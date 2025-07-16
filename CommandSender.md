a simple example
<pre>			
&lt;Pipe 
    name="Call Sender" 
    className="org.frankframework.pipes.SenderPipe"
&gt;
    &lt;Sender 
        className="org.frankframework.senders.CommandSender" 
        command="whoami"
    /&gt;
&lt;/Pipe&gt;
</pre>