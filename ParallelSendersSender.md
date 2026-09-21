The following is an example configuration for using the ParallelSendersSender:

	<Pipe
		name="Parallel processing"
		getInputFromSessionKey="originalMessage"
		>
		<ParallelSendersSender>
			<SenderWrapperSender>
				<SenderSeriesSender>
					<XsltSender

						styleSheetName="SkipEmptyTags/Copy.xsl">
						<Param name="timestamp" sessionKey="timestamp"/>
					</XsltSender>
					<IbisLocalSender

						javaListener="SendersExceptionInSubAdapter"
						isolated="true"/>
				</SenderSeriesSender>
			</SenderWrapperSender>
			<SenderWrapperSender  getInputFromSessionKey="originalMessage" storeResultInSessionKey="test">
				<SenderSeriesSender>
					<DelaySender
						name="delay 1000 ms"

						delayTime="1000"/>
					<XsltSender

						styleSheetName="SkipEmptyTags/Copy.xsl">
						<Param name="timestamp" sessionKey="timestamp"/>
					</XsltSender>
					<IbisLocalSender

						javaListener="CompareStringPipe"/>
				</SenderSeriesSender>
			</SenderWrapperSender>
			<SenderWrapperSender>
				<SenderSeriesSender>
					<XsltSender

						styleSheetName="SkipEmptyTags/Copy.xsl">
						<Param name="timestamp" sessionKey="timestamp"/>
					</XsltSender>
					<IbisLocalSender

						javaListener="CompareStringPipe"/>
					<DelaySender

						delayTime="1"/>
					<EchoSender/>
					<IbisJavaSender

						serviceName="ibis4test-CompareStringPipe"/>
					<LogSender/>
					<FixedResultSender

						returnString="&lt;email&gt;&lt;recipients&gt;&lt;recipient type='to'&gt;rfax@natned&lt;/recipient&gt;&lt;/recipients&gt;&lt;/email&gt;"/>
					<EchoSender/>
				</SenderSeriesSender>
			</SenderWrapperSender>
		</ParallelSendersSender>
		<Forward name="success" path="Echo"/>
	</Pipe>