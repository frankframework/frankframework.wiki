<pre>	
&lt;LadybugPipe name=&quot;RunTestReports&quot; 
	writeToLog=&quot;true&quot; enableReportGenerator=&quot;true&quot; exclude=&quot;${ladybug.adapter.excludeRegex}&quot;&gt;
	&lt;forward name=&quot;success&quot; path=&quot;NextPipe&quot; /&gt;
&lt;/LadybugPipe&gt;
</pre>