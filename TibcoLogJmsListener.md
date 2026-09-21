		<Receiver
			name="ApplicationLog" transactionAttribute="Required"
			numThreads="${numThreadsTibcoFFApplicationLog}">
			<TibcoLogJmsListener
				destinationName="jms/ApplicationLog" useReplyTo="false" jmsRealm="qcf_tibco_esb_ff_log" />
			<JdbcErrorStorage
				slotId="${instance.name}/ApplicationLog" />
		</Receiver>