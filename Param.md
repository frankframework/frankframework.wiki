You can use params on many pipes, for instance to import data into an xslt sheet:


`<XsltPipe name="doXslt" `
    `styleSheetName="ex3_doXslt_params/xsl/doXslt.xsl">`
    `<Param name="par1" sessionKey="parameter1" type="domdoc"/>`
    `<Param name="par2" sessionKey="parameter2" type="boolean"/>`
    `<Forward name="success" path="EXIT"/>`
    `<Forward name="failure" path="EXIT"/>`
`</XsltPipe>`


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

<XmlIfPipe 
	name="XmlIfPipe"
	getInputFromSessionKey="&lt;dummyXML/&gt;"
	xpathExpression="$ResultParam='true'"
	thenForwardName="NextPipe1"
	elseForwardName="NextPipe2">
	<Param name="ResultParam" xpathExpression="if(concat($Param1,$Param2) = $Param3) then 'true' else 'false'">
		<Param name="Param1" sessionKey="orgId"/>
		<Param name="Param2" sessionKey="beans" xpathExpression="/beans"  type="DOMDOC"/>
		<Param name="Param3" value="${fixedvalue}"/>
	</Param>
</XmlIfPipe>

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
