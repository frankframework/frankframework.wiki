# ESBJmsListener
- destinationName : is the queue name
- lookupdestination : is so that the jms/queuename isnt resolved from the server properties (kit/dar)
- messageProtocol : FF is a fire and forget protocol the sender uses
- queueConnectionFactoryName esb server reference: 


			<EsbJmsListener 
				name="BEIDS_Document_BUS_ComposeDocumentInteractive_1"
				destinationName="${BEIDS_Document_BUS_ComposeDocumentInteractive_1.queue}"
				lookupDestination="false"
				queueConnectionFactoryName="jms/qcf_tibco_esb_rr_large"
				messageProtocol="RR"/>
			