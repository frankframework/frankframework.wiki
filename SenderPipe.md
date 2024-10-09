Example for a SenderPipe containing a ESBJmsSender. Many other senders can be used.
<pre>	
			&lt;SenderPipe name=&quot;CallDeleteProcessData_1&quot; transactionAttribute=&quot;NotSupported&quot;&gt;
				&lt;SoapInputWrapper soapHeaderStyleSheet=&quot;Generic/xsl/soapHeader.xsl&quot;&gt;
					&lt;Param name=&quot;cid&quot; sessionKey=&quot;cid&quot;/&gt;
					&lt;Param name=&quot;mid&quot; sessionKey=&quot;mid&quot;/&gt;
					&lt;Param name=&quot;FromId&quot; value=&quot;BE_DocumentManagement_BUS.2&quot;/&gt;
					&lt;Param name=&quot;timestamp&quot; pattern=&quot;{now}&quot; type=&quot;DATETIME&quot;/&gt;
					&lt;Param name=&quot;destination&quot; value=&quot;${DeleteProcessData_1.queue}&quot;/&gt;
					&lt;Param name=&quot;conversationId&quot; sessionKey=&quot;conversationId&quot;/&gt;
				&lt;/SoapInputWrapper&gt;
				&lt;WsdlXmlInputValidator
					wsdl=&quot;Generic/wsdl/BE_BPM_UTL_1_DeleteProcessData_1_Concrete.wsdl&quot;
					soapBody=&quot;DeleteProcessDataRequest&quot;
					outputSoapBody=&quot;DeleteProcessDataResponse&quot;
					soapHeader=&quot;MessageHeader&quot;
					ignoreUnknownNamespaces=&quot;true&quot;&gt;
					&lt;Forward name=&quot;failure&quot; path=&quot;InternalMessageError&quot;/&gt;
					&lt;Forward name=&quot;parserError&quot; path=&quot;InvalidXmlError&quot;/&gt;
					&lt;Forward name=&quot;outputFailure&quot; path=&quot;InvalidBackendSystemResponse&quot;/&gt;
					&lt;Forward name=&quot;outputParserError&quot; path=&quot;InvalidBackendSystemResponse&quot;/&gt;
				&lt;/WsdlXmlInputValidator&gt;
				&lt;EsbJmsSender
					destinationName=&quot;${DeleteProcessData_1.queue}&quot;
					lookupDestination=&quot;false&quot; messageProtocol=&quot;RR&quot;
					queueConnectionFactoryName=&quot;jms/qcf_tibco_esb_rr&quot;
					timeOut=&quot;35000&quot;/&gt;
				&lt;EsbSoapOutputWrapper
					direction=&quot;UNWRAP&quot;
					removeOutputNamespaces=&quot;true&quot;/&gt;
				&lt;Forward name=&quot;success&quot; path=&quot;CheckDeleteProcessData_1Response&quot;/&gt;
				&lt;Forward name=&quot;timeout&quot; path=&quot;TimeoutError&quot;/&gt;
				&lt;Forward name=&quot;exception&quot; path=&quot;InternalError&quot;/&gt;
			&lt;/SenderPipe&gt;
</pre>