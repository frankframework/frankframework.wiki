The following is a simple example configuration for using the ForEachChildElementPipe:

<pre>
&lt;ForEachChildElementPipe name="HelloWorlds"
	elementXPathExpression="/items/item"&gt;

	&lt;IbisLocalSender
		javaListener="HelloWorld"/&gt;

	&lt;Forward name="success" path="EXIT"/&gt;
&lt;/ForEachChildElementPipe&gt;
</pre>