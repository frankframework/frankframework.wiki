# Old DSL
    <pipe className="nl.nn.adapterframework.pipes.GenericMessageSendingPipe" name="Send_Request">
       <inputWrapper /> 
       <inputValidator  /> 
       <sender  />
       <outputValidator  />
       <outputWrapper  />
       <forward name="success" path="succespath"/>
       <forward name="failure" path="failurepath"/>
       <forward name="exception" path="exeptionpath"/>
    </pipe>

# New DSL
    <SenderPipe name="Send_Request">
        <EsbSoapInputWrapper />
        <EsbSoapInputValidator />
        <EsbJmsSender name="Send_Request" />
        <EsbSoapOutputValidator />
        <EsbSoapOutputWrapper cmhVersion="2" direction="unwrap"/>
        <Forward name="success" path="succespath"/>
        <Forward name="failure" path="failurepath"/>
        <Forward name="exception" path="exeptionpath"/>
     </SenderPipe>