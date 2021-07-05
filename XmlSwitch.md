# Explanation
The XmlSwitchPipe is a useful pipe that helps to switch between different parts of the pipeline. It main purpose is to use its input and the sessionKeys to create a value which corresponds to one of the forward names. There are multiple ways it can create said value:
* 'xpathExpression' attribute can be used to extract the forward name out the input.
* 'styleSheetName' attribute can be used to specify the stylesheet that will extract the forward name out of the input.
* If none of the above attributes is specified, the name of the root element will be used if the input is xml, if the input is text, the text itself will be used.

There are some extra features to safeguard the XmlSwitchPipe:
* 'notFoundForwardName' attribute can be used to specify what pipe to forward to when no forward was found using the previously determined value.
* 'emptyForwardName' attribute can be used to specify what pipe to forward to when the previously determined value was empty.
* Finally, there's the 'storeForwardInSessionKey' attribute, which can be used to specify what sessionKey to store the forward name in.

# Examples
The following example is an one that uses an xpath to tell if there is 1 ore more items. It will return either 'true' or 'false'. The XmlSwitchPipe will then choose the appropriate forward.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
	xpathExpression="count(items/item) >= 1"&gt;
	&lt;forward name="true" path="Items"/&gt;
	&lt;forward name="false" path="NoItems"/&gt;
&lt;/XmlSwitchPipe&gt;
</pre>

The following example is an one that uses a stylesheet that will return a string, representing the forward to go to. If the string returned by the stylesheet does not represent a forward, the pipeline will forward to pipe 'NotFoundPipe', as specified in the 'notFoundForwardName' attribute.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
	styleSheetName="xsl/XmlSwitch.xsl"
	notFoundForwardName="NotFoundPipe"&gt;
	&lt;forward name="option1" path="Response1"/&gt;
	&lt;forward name="option2" path="Response2"/&gt;
	&lt;forward name="option3" path="Response3"/&gt;
&lt;/XmlSwitchPipe&gt;
</pre>

The following example is a little more complex. It uses an xpath again, but this time it returns the text of an element in the input xml. To safeguard this switch, we can use both the 'notFoundForwardName' and the 'emptyForwardName' attribute. The 'notFoundForwardName' can will be used when the value in the xml was not recognized as a forward name, while the 'emptyForwardName' will be used when, say, the input was in the wrong format so the xpath selection resulted in nothing.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
	xpathExpression="items/item1"
	notFoundForwardName="NotFoundPipe"
	emptyForwardname="EmptyPipe"&gt;
	&lt;forward name="value1" path="Response1"/&gt;
	&lt;forward name="value2" path="Response2"/&gt;
&lt;/XmlSwitchPipe&gt;
</pre>