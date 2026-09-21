a short example adapter:

		<Adapter name="LogFFVersion">
			<Receiver>
				<JavaListener name="LogVersion" />
			</Receiver>
			<Pipeline
				firstPipe="PutLogLineInSession">
				<Exits>
					<Exit name="EXIT" state="SUCCESS"  />
					<Exit name="ERROR" state="ERROR" />
				</Exits>
				<SenderPipe name="LogVersion">
					<LogSender 
						logCategory="SEC"/>
					<Forward name="success" path="EXIT"/>
					<Forward name="exception" path="ERROR"/>
				</SenderPipe>
			</Pipeline>
		</Adapter>