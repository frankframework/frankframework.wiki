# Explanation
The JsonPipe is used to convert json to xml and the other way around. Here are the attributes that can be used:

* **direction** attribute can be used to specify in which direction to convert. Possible values are `json2xml, xml2json`. Default value is `json2xml`.
* **version** attribute can be used to specify which version of the jsonpipe to use. This is used to support old systems.
* **addXmlRootElement** is applicable when direction is `json2xml`. It can be used to specify if a root element should be added to the resulting xml. This is useful when converting json that would result in multiple xml root tags, which is generally not a good idea. Possible values are `true, false`. Default value is `true`

# Examples
The following converts json to xml. Because the standard value of **direction** is json2xml, we don't have to specify it:
<pre>
&lt;JsonPipe name="JsonToXml"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
&lt;/JsonPipe&gt;
</pre>

The following example converts xml to json:
<pre>
&lt;JsonPipe name="XmlToJson"
    direction="XML2JSON"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
&lt;/JsonPipe&gt;
</pre>

The following converts json to xml and does not a root element to the result:
<pre>
&lt;JsonPipe name="JsonToXml"
    addXmlRootElement="false"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
&lt;/JsonPipe&gt;
</pre>