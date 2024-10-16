You can use params on many pipes, for instance to import data into an xslt sheet:

<pre>	
 &lt;XsltPipe name=&quot;doXslt&quot;
     styleSheetName=&quot;ex3_doXslt_params/xsl/doXslt.xsl&quot;&gt;
     &lt;Param name=&quot;par1&quot; sessionKey=&quot;parameter1&quot; type=&quot;domdoc&quot;/&gt;
     &lt;Param name=&quot;par2&quot; sessionKey=&quot;parameter2&quot; type=&quot;boolean&quot;/&gt;
     &lt;Forward name=&quot;success&quot; path=&quot;EXIT&quot;/&gt;
     &lt;Forward name=&quot;failure&quot; path=&quot;EXIT&quot;/&gt;
 &lt;/XsltPipe&gt;
</pre>

or pass information to sub adapters:

			<SenderPipe name="ProduceDocumentBackend">
				<IbisLocalSender 
					name="ProduceDocumentBackend" 
					javaListener="ProduceDocumentBackend">
					<Param name="conversationId"    		sessionKey="conversationId"	/>
					<Param name="OperationName"    			value="ProduceDocumentBatch"	/>
					<Param name="OperationVersion"    		value="1"	/>
				</IbisLocalSender>
				<Forward name="success" path="EXIT"/>
				<Forward name="exception" path="Error"/>
			</SenderPipe>

An important aspect of params is that you can use parameters as an in-promptu xslt transformation with its own params. In this way you can gather input from various sessionkeys to use as input.

An example for an XmlIfPipe with multiple inputs:

<pre>	
&lt;XmlIfPipe 
	name=&quot;XmlIfPipe&quot;
	getInputFromSessionKey=&quot;&amp;lt;dummyXML/&amp;gt;&quot;
	xpathExpression=&quot;$ResultParam=&apos;true&apos;&quot;
	thenForwardName=&quot;NextPipe1&quot;
	elseForwardName=&quot;NextPipe2&quot;&gt;
	&lt;Param name=&quot;ResultParam&quot; xpathExpression=&quot;if(concat($Param1,$Param2) = $Param3) then &apos;true&apos; else &apos;false&apos;&quot;&gt;
		&lt;Param name=&quot;Param1&quot; sessionKey=&quot;orgId&quot;/&gt;
		&lt;Param name=&quot;Param2&quot; sessionKey=&quot;beans&quot; xpathExpression=&quot;/beans&quot;  type=&quot;DOMDOC&quot;/&gt;
		&lt;Param name=&quot;Param3&quot; value=&quot;${fixedvalue}&quot;/&gt;
	&lt;/Param&gt;
&lt;/XmlIfPipe&gt;

</pre>

an http sender which determines its url and headers dynamically with sessionkeys:

				<HttpSender name="SendMessage"
					methodType="POST"
					timeout="30000"
					headersParams="Accept,Content-Type,Cookie,Pragma,Authorization">
					
					<Param name="url" xpathExpression="concat($endpoint, $uri)" value="&lt;dummy/&gt;">
						<Param name="endpoint" value="${magnumquestionnairestatus.endpoint}"/>
						<Param name="uri" value="/cmd/ws/receiveMedicalQuestionnaireStatusUpdate1.wsdl"/>
					</Param>
					<!-- Update below parameters when necessary -->
					<Param name="Accept" value="text/xml"/>
					<Param name="Content-Type" value="text/xml"/>
					<Param name="Cookie" sessionKey="headers" xpathExpression="/headers/header[@name='Cookie']" defaultValue=""/>
					<Param name="Pragma" sessionKey="headers" xpathExpression="/headers/header[@name='Pragma']" defaultValue=""/>
					<Param name="Authorization" sessionKey="headers" xpathExpression="/headers/header[@name='Authorization']"/>
				</HttpSender>
