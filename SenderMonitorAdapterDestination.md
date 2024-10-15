<pre>	

&lt;monitoring active=&quot;${monitoring.enabled}&quot;&gt;
	&lt;destination name=&quot;MONITOR_LOG&quot; className=&quot;org.frankframework.monitoring.SenderMonitorAdapter&quot;&gt;
		&lt;sender className=&quot;org.frankframework.senders.LogSender&quot; logCategory=&quot;monitoring&quot;/&gt;
	&lt;/destination&gt;
&lt;/monitoring&gt;
</pre>