
		<Receiver maxRetries="0" transactionAttribute="NotSupported">
			<FrankListener name="TestFrankListenerWithException"/>
			<JdbcErrorStorage slotId="FrankSenderListenerTestErrors" />
		</Receiver>