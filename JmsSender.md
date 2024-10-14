Example
<pre>
&lt;SenderPipe name=&quot;CallGetOutputPreference_2&quot;&gt;
					&lt;EsbSoapInputWrapper
							cmhVersion=&quot;2&quot;
							addOutputNamespace=&quot;true&quot;&gt;
						&lt;Param name=&quot;destination&quot; value=&quot;${name.queue}&quot;/&gt;
						&lt;Param name=&quot;conversationId&quot; sessionKey=&quot;conversationId&quot;/&gt;
					&lt;/EsbSoapInputWrapper&gt;
					&lt;EsbSoapInputValidator
							schemaLocation=&quot;namespace path/to/xsd.xsd&quot;
							soapBody=&quot;roottag&quot;
							cmhVersion=&quot;2&quot;&gt;
						&lt;Forward name=&quot;failure&quot; path=&quot;InternalError&quot;/&gt;
						&lt;Forward name=&quot;parserError&quot; path=&quot;InternalError&quot;/&gt;
					&lt;/EsbSoapInputValidator&gt;
					&lt;EsbJmsSender
						destinationName=&quot;${name.queue}&quot;
						lookupDestination=&quot;false&quot; messageProtocol=&quot;RR&quot;
						queueConnectionFactoryName=&quot;jms/qcf_tibco_esb_rr&quot;/&gt;
					&lt;EsbSoapOutputValidator
						schemaLocation=&quot;namespace path/to/xsd.xsd&quot;
						soapBody=&quot;roottag&quot;
						cmhVersion=&quot;2&quot;&gt;
						&lt;Forward name=&quot;failure&quot; path=&quot;InternalError&quot;/&gt;
						&lt;Forward name=&quot;parserError&quot; path=&quot;InternalError&quot;/&gt;
					&lt;/EsbSoapOutputValidator&gt;
					&lt;EsbSoapOutputWrapper
						storeResultInSessionKey=&quot;GetOutputPreferenceResults&quot;
						cmhVersion=&quot;2&quot;
						direction=&quot;unwrap&quot;
						removeOutputNamespaces=&quot;true&quot;/&gt;
					&lt;Forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
					&lt;Forward name=&quot;timeout&quot; path=&quot;TimeoutError&quot;/&gt;
					&lt;Forward name=&quot;exception&quot; path=&quot;InternalError&quot;/&gt;
				&lt;/SenderPipe&gt;

</pre>