
					<sender getInputFromSessionKey="originalMessage" storeResultInSessionKey="test">
						<SenderSeries>
							<DelaySender
								name="delay 1000 ms"
								className="org.frankframework.senders.DelaySender"
								delayTime="1000"
								/>
							<XsltSender
								styleSheetName="XsltPipe/copy.xsl">
								<param name="timestamp" sessionKey="timestamp"/>
							</XsltSender>
							<IbisLocalSender
								javaListener="CompareStringPipe"
							/>
						</SenderSeries>
					</sender>