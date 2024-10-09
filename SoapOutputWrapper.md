For an Adapter, wrap with a customheader stylesheet
<pre>					
&lt;SoapOutputWrapper soapHeaderStyleSheet=&quot;ComposeDocumentInteractive_1/xsl/responseSoapHeader.xsl&quot;&gt;
	&lt;Param name=&quot;cid&quot; sessionKey=&quot;cid&quot;/&gt;
	&lt;Param name=&quot;destination&quot; value=&quot;${BEIDS_Document_BUS_ComposeDocumentInteractive_1.queue}&quot;/&gt;
&lt;/SoapOutputWrapper&gt;
</pre>

For an Adapter wrap

<pre>					
&lt;SoapOutputWrapper&gt;
	&lt;Param name=&quot;errorCode&quot; sessionKey=&quot;errorCode&quot;/&gt;
	&lt;Param name=&quot;errorReason&quot; sessionKey=&quot;errorReason&quot;/&gt; 
	&lt;Param name=&quot;destination&quot; value=&quot;${GetPlanData_3.queue}&quot;/&gt;
&lt;/SoapOutputWrapper&gt;
</pre>

For a sender, unwrap
<pre>					
&lt;EsbSoapOutputWrapper
	direction=&quot;UNWRAP&quot;
	removeOutputNamespaces=&quot;true&quot;/&gt;
</pre>
