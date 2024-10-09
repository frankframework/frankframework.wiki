replace can be set to empty("") to delete a string

<pre>	
&lt;ReplacerPipe
	name=&quot;removeDeclaration&quot;
	find=&quot;findthisstring&quot;
	replace=&quot;repalcewiththis&quot;&gt;
	&lt;Forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/ReplacerPipe&gt;
</pre>