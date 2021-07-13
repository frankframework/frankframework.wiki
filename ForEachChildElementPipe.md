# Explanation
The ForEachChildElementPipe is a pipe that can be used to iterate over a list of objects. There are multiple ways this pipe obtains that list:
* When none of the following attributes are specified, it will iterate over each of the direct children of the root element of the xml input

The following is a simple example configuration for using the ForEachChildElementPipe:

<pre>
&lt;ForEachChildElementPipe name="HelloWorlds"
	elementXPathExpression="/items/item"&gt;

	&lt;IbisLocalSender
		javaListener="HelloWorld"/&gt;

	&lt;Forward name="success" path="EXIT"/&gt;
&lt;/ForEachChildElementPipe&gt;
</pre>