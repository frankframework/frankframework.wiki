<pre>	
&lt;monitoring&gt;
	&lt;monitor name=&quot;Message in Error&quot; type=&quot;FUNCTIONAL&quot; destinations=&quot;MONITOR_LOG&quot;&gt;
		&lt;trigger className=&quot;org.frankframework.monitoring.Alarm&quot; severity=&quot;WARNING&quot;&gt;
			&lt;event&gt;Receiver Moved Message to ErrorStorage&lt;/event&gt;
		&lt;/trigger&gt;
		&lt;trigger className=&quot;org.frankframework.monitoring.Clearing&quot; severity=&quot;WARNING&quot;&gt;
			&lt;event&gt;Receiver Moved Message to ErrorStorage&lt;/event&gt;
		&lt;/trigger&gt;
	&lt;/monitor&gt;
&lt;/monitoring&gt;
</pre>
