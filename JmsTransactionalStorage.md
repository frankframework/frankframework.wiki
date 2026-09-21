
### Can be used for creating a message log with the incoming messages

```
<Receiver name="MyReceiver"
	transactionAttribute="Required">
	<JmsListener name="MyListener"

		destinationName="${queuename}"
		jmsRealm="${realm}"
		lookupDestination="false"/>
	<JmsMessageLog
		jmsRealm="jdbc"
		slotId="StubResponder/EMSFF"
		retention="7"/>
</Receiver>
```
### Can be used for creating a message log with the outgoing messages
```
t.b.d.
```

