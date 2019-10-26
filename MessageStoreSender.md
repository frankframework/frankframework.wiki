# Examples

Example configuration:
```
                <sender
                        className="nl.nn.adapterframework.jdbc.MessageStoreSender"
                        jmsRealm="jdbc"
                        slotId="${instance.name}/ServiceName"
                        sessionKeys="key1,key2"
                        >
                        <param name="messageId" xpathExpression="/Envelope/Header/MessageID"/>
                </sender>
                <!-- DummyTransactionalStorage to enable messagestore browser in the console (JdbcTransactionalStorage would store an extra record in the ibisstore) -->
                <messageLog
                        className="nl.nn.adapterframework.jdbc.DummyTransactionalStorage"
                        jmsRealm="jdbc"
                        slotId="${instance.name}/ServiceName"
                        type="M"
                />
```