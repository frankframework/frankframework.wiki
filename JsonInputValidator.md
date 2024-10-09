Validates JSON against a xsd scheme

<pre>	
&lt;JsonInputValidator schema=&quot;/Validators/jsd/Items.jsd&quot;
	root=&quot;Item_Request&quot; subSchemaPrefix=&quot;/components/&quot;&gt;
	&lt;forward name=&quot;failure&quot; path=&quot;InputValidationFailure&quot; /&gt;
	&lt;forward name=&quot;outputFailure&quot; path=&quot;OutputValidationFailure&quot; /&gt;
&lt;/JsonInputValidator&gt;
</pre>
