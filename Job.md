
## Starting a process based on a schedule 
```xml
<Scheduler>
   <Job name="Mysheduler"
              adapterName="Mysheduler_adapter"
              description="start adapter 10:15 AM on the 15th day of every month."
              cronExpression="0 15 10 15 * ?"
              receiverName="My_Receiver"
              function="sendMessage">
              <Locker objectId="myLocker" datasourceName="jdbc"/>
         </Job>
 </Scheduler>
```