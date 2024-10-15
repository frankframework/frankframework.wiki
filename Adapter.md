a short example adapter:

		<adapter name="LogFFVersion">
			<Receiver>
				<JavaListener 	
					name="LogFFVersion" />
			</Receiver>
			<pipeline
				firstPipe="PutLogLineInSession">
				<exits>
					<exit
						state="success"
						name="EXIT" />
					<exit
						state="error"
						name="ERROR" />
				</exits>
				<pipe name="LogVersion"
					className="nl.nn.adapterframework.pipes.SenderPipe">
					<sender className="nl.nn.adapterframework.senders.LogSender" 
					logCategory="SEC"/>
					<forward name="success" path="EXIT"/>
					<forward name="exception" path="ERROR"/>
				</pipe>

			</pipeline>
		</adapter> 	