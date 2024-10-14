			<SenderPipe name="SenderPipe">
				<MessageLog  className="nl.nn.adapterframework.jdbc.JdbcTransactionalStorage"
					slotId="${applicationId}/Generic_HandleCase_1" />
				<EsbSoapInputWrapper
					cmhVersion="2"
					addOutputNamespace="true" >
					<Param name="destination" value="${name.queue}" />
					<Param name="conversationId" sessionKey="conversationId"/>
				</EsbSoapInputWrapper>
				<EsbSoapInputValidator
					schemaLocation="namespace4 path/to/xsd.xsd"
					soapBody="roottag"
					cmhVersion="2">
					<Forward name="failure" path="InternalMessageError"/>
					<Forward name="parserError" path="InternalMessageError"/>
				</EsbSoapInputValidator>
				<EsbJmsSender
					destinationName="${queue.name}"
					lookupDestination="false" messageProtocol="FF"
					queueConnectionFactoryName="jms/qcf_tibco_esb_ff"/>
				<Forward name="success"   path="EXIT" />
				<Forward name="timeout"   path="TimeoutError" />
				<Forward name="exception" path="InvalidBackendSystemResponse" />
			</SenderPipe>