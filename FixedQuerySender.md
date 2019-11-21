The following is a simple example configuration for using the FixedQuerySender:

	<pipe name="fixedSelect" className="nl.nn.adapterframework.pipes.GenericMessageSendingPipe">
		<sender className="nl.nn.adapterframework.jdbc.FixedQuerySender" query="SELECT * FROM IBISPROP WHERE VALUE = ?" queryType="select" jmsRealm="jdbc">
			<param name="value" xpathExpression="request/value" />
		</sender>
		<forward name="success" path="EXIT" />
	</pipe>