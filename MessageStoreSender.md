# Examples

Example configuration:
```
                <MessageStoreSender

                        jmsRealm="jdbc"
                        slotId="${instance.name}/ServiceName"
                        sessionKeys="key1,key2">
                        <Param name="messageId" xpathExpression="/Envelope/Header/MessageID"/>
                </MessageStoreSender>
                <!-- DummyTransactionalStorage to enable messagestore browser in the console (JdbcTransactionalStorage would store an extra record in the ibisstore) -->
                                <MessageLog
                        jmsRealm="jdbc"
                        slotId="${instance.name}/ServiceName"
                        type="M"
                />
```