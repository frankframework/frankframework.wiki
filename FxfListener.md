
		<Receiver transactionAttribute="Required">
			<FxfListener
				destinationName="${jms.destination.i4testiaf_in}" jmsRealm="qcf" messageSelector="SOURCE='${hostname}_I4TIAFFXF3'"
				createProcessedDirectory="true"/>
			<JdbcErrorStorage
				slotId="${applicationId}/FxF3InListener" />
		</Receiver>