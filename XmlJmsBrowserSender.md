# Examples

example (input):
```
   <browse>
      <jmsRealm>qcf</jmsRealm>
      <destinationName>jms/GetPolicyDetailsRequest</destinationName>
      <destinationType>QUEUE</destinationType>
   </browse>
```

example (browse output):
```
   <result>
            <items count="2">
               <item>
                  <timestamp>Thu Nov 20 13:36:31 CET 2014</timestamp>
                  <messageId>ID:LPAB00000003980-61959-1416486781822-3:5:33:1:1</messageId>
                  <correlationId>...</correlationId>
                  <message><![CDATA[...]]></message>
               </item>
               <item>
                  <timestamp>Thu Dec 12 11:59:22 CET 2014</timestamp>
                  <messageId>ID:LPAB00000003980-58359-1721486799722-3:4:19:1:1</messageId>
                  <correlationId>...</correlationId>
                  <message><![CDATA[...]]></message>
               </item>
            </items>
   </result>
 ```

example (remove output):
```
   <result>
            <itemsRemoved>2</itemsRemoved>
   </result>
```