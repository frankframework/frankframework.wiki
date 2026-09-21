The following is a simple example configuration for using the FixedQuerySender:

	<SenderPipe name="fixedSelect">
		<FixedQuerySender  query="SELECT * FROM IBISPROP WHERE VALUE = ?" queryType="select" jmsRealm="jdbc">
			<Param name="value" xpathExpression="request/value" />
		</FixedQuerySender>
		<Forward name="success" path="EXIT" />
	</SenderPipe>