```
<Sender getInputFromSessionKey="originalMessage" storeResultInSessionKey="test">
	<SenderSeries>
		<DelaySender
			name="delay 1000 ms"

			delayTime="1000"/>
		<XsltSender
			styleSheetName="XsltPipe/copy.xsl">
			<Param name="timestamp" sessionKey="timestamp"/>
		</XsltSender>
		<IbisLocalSender
			javaListener="CompareStringPipe"/>
	</SenderSeries>
</Sender>
```