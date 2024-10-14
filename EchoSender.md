			<pipe name="EchoSender"
				className="org.frankframework.pipes.SenderPipe">
				<inputWrapper className="org.frankframework.extensions.fxf.FxfWrapperPipe"
					flowId="NNX01234" fxfVersion="3.2" cmhVersion="2" createFolder="true"/>
				<inputValidator
					className="org.frankframework.extensions.fxf.FxfXmlValidator"
					fxfVersion="3.2" />
				<sender className="org.frankframework.senders.EchoSender" />
				<forward name="success" path="EXIT" />
			</pipe>