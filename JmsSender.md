<SenderPipe name="CallGetOutputPreference_2">
					<EsbSoapInputWrapper
							cmhVersion="2"
							addOutputNamespace="true">
						<Param name="destination" value="${name.queue}"/>
						<Param name="conversationId" sessionKey="conversationId"/>
					</EsbSoapInputWrapper>
					<EsbSoapInputValidator
							schemaLocation="namespace path/to/xsd.xsd"
							soapBody="roottag"
							cmhVersion="2">
						<Forward name="failure" path="InternalError"/>
						<Forward name="parserError" path="InternalError"/>
					</EsbSoapInputValidator>
					<EsbJmsSender
						destinationName="${name.queue}"
						lookupDestination="false" messageProtocol="RR"
						queueConnectionFactoryName="jms/qcf_tibco_esb_rr"/>
					<EsbSoapOutputValidator
						schemaLocation="namespace path/to/xsd.xsd"
						soapBody="roottag"
						cmhVersion="2">
						<Forward name="failure" path="InternalError"/>
						<Forward name="parserError" path="InternalError"/>
					</EsbSoapOutputValidator>
					<EsbSoapOutputWrapper
						storeResultInSessionKey="GetOutputPreferenceResults"
						cmhVersion="2"
						direction="unwrap"
						removeOutputNamespaces="true"/>
					<Forward name="success" path="NextPipe"/>
					<Forward name="timeout" path="TimeoutError"/>
					<Forward name="exception" path="InternalError"/>
				</SenderPipe>