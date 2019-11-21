The following is an example configuration for using the ParallelSendersSender:

	<pipe
		name="Parallel processing"
		getInputFromSessionKey="originalMessage"
		>
		<sender className="nl.nn.adapterframework.senders.ParallelSenders">
			<sender className="nl.nn.adapterframework.senders.SenderWrapper">
				<sender className="nl.nn.adapterframework.senders.SenderSeries">
					<sender
						className="nl.nn.adapterframework.senders.XsltSender"
						styleSheetName="SkipEmptyTags/Copy.xsl"
						>
						<param name="timestamp" sessionKey="timestamp"/>
					</sender>
					<sender
						className="nl.nn.adapterframework.senders.IbisLocalSender"
						javaListener="SendersExceptionInSubAdapter"
						isolated="true"
					/>
				</sender>
			</sender>
			<sender className="nl.nn.adapterframework.senders.SenderWrapper" getInputFromSessionKey="originalMessage" storeResultInSessionKey="test">
				<sender className="nl.nn.adapterframework.senders.SenderSeries">
					<sender
						name="delay 1000 ms"
						className="nl.nn.adapterframework.senders.DelaySender"
						delayTime="1000"
						/>
					<sender
						className="nl.nn.adapterframework.senders.XsltSender"
						styleSheetName="SkipEmptyTags/Copy.xsl"
						>
						<param name="timestamp" sessionKey="timestamp"/>
					</sender>
					<sender
						className="nl.nn.adapterframework.senders.IbisLocalSender"
						javaListener="CompareStringPipe"
					/>
				</sender>
			</sender>
			<sender className="nl.nn.adapterframework.senders.SenderWrapper">
				<sender className="nl.nn.adapterframework.senders.SenderSeries">
					<sender
						className="nl.nn.adapterframework.senders.XsltSender"
						styleSheetName="SkipEmptyTags/Copy.xsl"
						>
						<param name="timestamp" sessionKey="timestamp"/>
					</sender>
					<sender
						className="nl.nn.adapterframework.senders.IbisLocalSender"
						javaListener="CompareStringPipe"
					/>
					<sender
						className="nl.nn.adapterframework.senders.DelaySender"
						delayTime="1"
					/>
					<sender
						className="nl.nn.adapterframework.senders.EchoSender"
					/>
					<sender
						className="nl.nn.adapterframework.senders.IbisJavaSender"
						serviceName="ibis4test-CompareStringPipe"
					/>
					<sender
						className="nl.nn.adapterframework.senders.LogSender"
					/>
					<sender
						className="nl.nn.adapterframework.senders.FixedResultSender"
						returnString="&lt;email&gt;&lt;recipients&gt;&lt;recipient type='to'&gt;rfax@natned&lt;/recipient&gt;&lt;/recipients&gt;&lt;/email&gt;"
					/>
					<sender
						className="nl.nn.adapterframework.senders.EchoSender"
					/>
				</sender>
			</sender>
		</sender>
		<forward name="success" path="Echo"/>
	</pipe>