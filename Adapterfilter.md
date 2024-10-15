	example:


<pre>	
&lt;monitor name=&quot;Sender timeout&quot; destinations=&quot;MONITOR_LOG&quot;&gt;
		&lt;trigger className=&quot;org.frankframework.monitoring.Alarm&quot; eventCode=&quot;Sender Timeout&quot; severity=&quot;CRITICAL&quot; threshold=&quot;10&quot; period=&quot;3600&quot;&gt;
			&lt;adapterfilter adapter=&quot;TransactionHandlingMandatory&quot;&gt;
				&lt;source&gt;Pipe [Send transacted message to mandatory subadapter]&lt;/source&gt;
			&lt;/adapterfilter&gt;
			&lt;adapterfilter adapter=&quot;TransactionHandlingMandatorySubAdapter&quot;&gt;
				&lt;source&gt;Pipe [Continue if this call was transacted]&lt;/source&gt;
			&lt;/adapterfilter&gt;
		&lt;/trigger&gt;
	&lt;/monitor&gt;
</pre>
