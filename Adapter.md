a short example adapter:

		<Adapter name="LogFFVersion">
			<Receiver>
				<JavaListener
					name="LogFFVersion" />
			</Receiver>
			<Pipeline
				firstPipe="PutLogLineInSession">
				<Exits>
					<Exit
										state="SUCCESS"
						name="EXIT" />
					<Exit
										state="ERROR"
						name="ERROR" />
				</Exits>
				<SenderPipe name="LogVersion">
					<LogSender
					logCategory="SEC"/>
					<Forward name="success" path="EXIT"/>
					<Forward name="exception" path="ERROR"/>
				</SenderPipe>

			</Pipeline>
		</Adapter>