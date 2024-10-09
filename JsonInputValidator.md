Validates JSON against a xsd scheme

<pre>	
	&lt;JsonInputValidator schema=&quot;/path/to/xsd.jsd&quot;
		root=&quot;Item_Request&quot; subSchemaPrefix=&quot;/components/&quot;&gt;
		&lt;forward name=&quot;failure&quot; path=&quot;NextPipe&quot; /&gt;
		&lt;forward name=&quot;outputFailure&quot; path=&quot;NextPipe&quot; /&gt;
	&lt;/JsonInputValidator&gt;
</pre>
