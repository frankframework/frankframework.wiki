The XsltPipe is what you use when you want to apply transformation on data.
It can make use of an xsl file, or an xpath.
The xsl file, or stylesheet, is specified in the 'styleSheetName' attribute,
but can also be variable, if you use the 'styleSheetNameSessionKey' attribute.
If specified, it will take the path to the stylesheet out of the specified sessionKey.

Here's an example using an xsl file:
<pre>
&lt;XsltPipe
    name="TransformXml"
    styleSheetName="TransformXml/xsl/TransformXml.xsl"
    &gt;
    &lt;Forward name="success" path="NextPipe"/&gt;
&lt;/XsltPipe&gt;
</pre>

Here's an example using an xpath:
<pre>
&lt;XsltPipe
    name="SelectXml"
    xpathExpression="testRoot/testElement"
    &gt;
    &lt;Forward name="success" path="NextPipe"/&gt;
&lt;/XsltPipe&gt;
</pre>

There's one more important thing to know about the XsltPipe, which is Params.
You can use params to pass additional information to the stylesheet.
When using params, it's important to set the 'type' attribute of the Param, so that the information can be used properly by the stylesheet.
you can find all the possible values for attribute 'type' in the ibisdoc.: https://ibis4example.ibissource.org/iaf/ibisdoc/
Here's an example of the XsltPipe using Params:
<pre>
&lt;XsltPipe name="doXslt" styleSheetName="ex3_doXslt_params/xsl/doXslt.xsl"&gt;
    &lt;Param name="par1" sessionKey="parameter1" type="domdoc"/&gt;
    &lt;Param name="par2" sessionKey="parameter2" type="boolean"/&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/XsltPipe&gt;
</pre>