		<receiver 
			name="ApplicationLog" transactionAttribute="Required"
			numThreads="${numThreadsTibcoFFApplicationLog}">
			<listener
				className="nl.nn.adapterframework.extensions.tibco.TibcoLogJmsListener"
				destinationName="jms/ApplicationLog" useReplyTo="false" jmsRealm="qcf_tibco_esb_ff_log" />
			<errorStorage className="nl.nn.adapterframework.jdbc.JdbcTransactionalStorage"
				slotId="${instance.name}/ApplicationLog" />
		</receiver>