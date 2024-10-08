Escape xml(ENCODE) or unescape already escaped xml(DECODE). You can use substringStart and to define a section that you want escaped. 
If not used the entire message is encoded

<pre>			
&lt;EscapePipe
	direction=&quot;ENCODE&quot;
	name=&quot;UnescapeXML&quot;&gt;
	substringStart=&quot;&amp;lt;xmltag&amp;gt;&quot;
	substringEnd=&quot;&amp;lt;/xmltag&amp;gt;&quot;
	&lt;Forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/EscapePipe&gt;
</pre>