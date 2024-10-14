example:

		<Receiver>
			<EsbJmsListener destinationName="${queue.name}"
				queueConnectionFactoryName="jms/qcf_tibco_esb_rr"
				messageProtocol="RR"
				lookupDestination="false"/>
		</Receiver>