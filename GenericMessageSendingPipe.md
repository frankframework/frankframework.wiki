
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