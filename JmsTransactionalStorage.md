
### Can be used for creating a message log with the incoming messages

```
<receiver name="MyReceiver" 
	transactionAttribute="Required">
	<listener name="MyListener"
		className="nl.nn.adapterframework.jms.JmsListener"
		destinationName="${queuename}"
		jmsRealm="${realm}"
		lookupDestination="false"/>
	<messageLog className="nl.nn.adapterframework.jdbc.JdbcTransactionalStorage"
		jmsRealm="jdbc"
		slotId="StubResponder/EMSFF"
		retention="7"/>
</receiver>
```
### Can be used for creating a message log with the outgoing messages 
```
t.b.d.
```

