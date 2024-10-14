
		<receiver transactionAttribute="Required">
			<listener className="org.frankframework.extensions.fxf.FxfListener"
				destinationName="${jms.destination.i4testiaf_in}" jmsRealm="qcf" messageSelector="SOURCE='${hostname}_I4TIAFFXF3'"
				createProcessedDirectory="true" />
			<errorStorage className="org.frankframework.jdbc.JdbcTransactionalStorage"
				slotId="${applicationId}/FxF3InListener" />
		</receiver>