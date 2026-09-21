			<SenderPipe name="EchoSender">
				<FxfInputWrapper
					flowId="NNX01234" fxfVersion="3.2" cmhVersion="2" createFolder="true"/>
				<FxfXmlInputValidator
					fxfVersion="3.2" />
				<EchoSender/>
				<Forward name="success" path="EXIT" />
			</SenderPipe>