# ESBJmsListener
- destinationName : is the queue name
- lookupdestination : is so that the jms/queuename isnt resolved from the server properties (kit/dar)
- messageProtocol : FF is a fire and forget protocol the sender uses
- jmsRealm : 


               listener
			name="ChangePhoneNumberOrMailAddress"
			className="nl.nn.adapterframework.extensions.esb.EsbJmsListener"
			destinationName="ESB.DeltaLloyd.BS.Cervis.1.ChangePhoneNumberOrMailAddress.1.Action"
			lookupDestination="false"
			messageProtocol="FF"
			jmsRealm="qcf_tibco_esb_ff" 
               listener
			