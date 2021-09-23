# Explanation
This pipe can be used to determine the path to the next pipe based on conditional expressions that return a boolean. There are different ways of determining the condition on which the next path will be determined such as:

* **expressionValue** this needs to be used in combination with xpathExpression, so that when the value returned by the xpath will match the expressionValue's value the boolean will evaluate to true, which in turn will match the first forward specified.
if not specified, a non-empty result leads to the 'then'-forward, an empty result to 'else'-forward.

# Example
```
<pipe name="isParentRelationSet" 
	className="nl.nn.adapterframework.pipes.XmlIf"
	xpathExpression="number(/rows/row) > 0"
	getInputFromSessionKey="updatedRows"
	preserveInput="True">

	<forward name="then" path="SetIS_PARENT_RECORD" />
	<forward name="else" path="EXIT" />
</pipe>
```

* **thenForwardName** When the input matches the expressionValue, the flow will go to the forward name that matches the value of the thenForwardName attribute
In the following example when input is 
```
<tests>
  <test>hallo</test>
</tests>
The path aap will be followed
```
# Example

```

<pipe name="testpipe" 
	className="nl.nn.adapterframework.pipes.XmlIf"
	thenForwardName="aap"
        expressionValue="hallo"
	xpathExpression="tests/test">

	<forward name="then" path="EXIT" />
        <forward name="else" path="EXIT" />
	<forward name="aap" path="EXIT" />
</pipe>
```

* **xsltVersion** This element defines the version of the xslt compiler, the default is 2. 
