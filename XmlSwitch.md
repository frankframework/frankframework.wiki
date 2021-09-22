# Explanation
The XmlSwitchPipe is a useful pipe that helps to switch between different parts of the pipeline. It main purpose is to use its input and the sessionKeys to create a value which corresponds to one of the forward names. If there are no forwards specified, the value itself will be used as the path to go to. There are multiple ways it can create said value:

* **sessionKey** attribute can be used to extract the input from a certain sessionKey. This can be combined with the following 2 attributes:
* **xpathExpression** attribute can be used to extract the forward name out of the input.
* **styleSheetName** attribute can be used to specify the stylesheet that will extract the forward name out of the input. It is not possible to specify both **xpathExpression** and **styleSheetName**
* If neither **xpathExpression** nor **styleSheetName** is specified, the name of the root element will be used if the input is xml, or the text itself, if the input is text.

There are some extra features to safeguard the XmlSwitchPipe:

* **notFoundForwardName** attribute can be used to specify what pipe to forward to when no forward was found using the previously determined value.
* **emptyForwardName** attribute can be used to specify what pipe to forward to when the previously determined value was empty.
* Finally, there's the **storeForwardInSessionKey** attribute, which can be used to specify what sessionKey to store the forward name in.

# Examples
The following example uses an xpath to tell if there is 1 ore more items. It will return either `true` or `false`. The XmlSwitchPipe will then choose the appropriate forward.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
    xpathExpression="count(items/item) >= 1"&gt;
    &lt;Forward name="true" path="Items"/&gt;
    &lt;Forward name="false" path="NoItems"/&gt;
&lt;/XmlSwitchPipe&gt;
</pre>

The following example uses a stylesheet that will return a string, representing the forward to go to. If the string returned by the stylesheet does not represent a forward, the pipeline will use forward `NotFoundFoward` to forward to pipe `NotFoundPipe`, as specified in the **notFoundForwardName** attribute.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
    styleSheetName="xsl/XmlSwitch.xsl"
    notFoundForwardName="NotFoundPipe"&gt;
    &lt;Forward name="option1" path="Response1"/&gt;
    &lt;Forward name="option2" path="Response2"/&gt;
    &lt;Forward name="option3" path="Response3"/&gt;
    &lt;Forward name="NotFoundForward" path="NotFoundPipe"/&gt;
&lt;/XmlSwitchPipe&gt;
</pre>

The following example is a little more complex. It uses an xpath again, but this time it returns the text of an element in the input xml. To safeguard this switch, we can use both the **notFoundForwardName** and the **emptyForwardName** attribute. The **notFoundForwardName** will be used when the value in the xml was not recognized as a forward name. It specifies which forward to use in this case. The **emptyForwardName** will be used when, say, the input was in the wrong format so the xpath selection resulted in nothing. Here we do something that isn't really recommended, but is possible. We haven't defined a forward to be used by the **emptyForwardName** attribute, so it uses the attribute value as forward path. This means it will forward to a pipe with name `NotFoundPipe`.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
    xpathExpression="items/item1"
    notFoundForwardName="NotFoundPipe"
    emptyForwardName="EmptyForward"&gt;
    &lt;Forward name="value1" path="Response1"/&gt;
    &lt;Forward name="value2" path="Response2"/&gt;
    &lt;Forward name="EmptyForward" path="EmptyPipe"/&gt;
&lt;/XmlSwitchPipe&gt;
</pre>

In this example we use the same trick as before of not defining forwards, but using the attribute value as forward path instead, but now we take it one step further. Here we don't define any forwards. This means it will try to find a forward with name that matches the result value of the specified xpath. If it can't find one, it will take the value of **notFoundForwardName** and try to find a pipe with a corresponding name. If the result of the xpath is empty, it will take the value of **emptyForwardName** and try to find a pipe with a corresponding name. Unlike other pipes, if all of this fails, it will not forward to the next pipe that is found in the pipeline, but it will throw an exception instead.
<pre>
&lt;XmlSwitchPipe name="doSwitch"
    xpathExpression="items/item1"
    notFoundForwardName="NotFoundPipe"
    emptyForwardName="EmptyPipe"&gt;
&lt;/XmlSwitchPipe&gt;
</pre>