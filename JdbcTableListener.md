example		

                <Receiver transactionAttribute="NotSupported">
			<JdbcTableListener tableName="MESSAGES"
				keyField="ID"
				statusField="COMPARE_STATUS"
				statusValueAvailable="READY"
				statusValueInProcess="BUSY"
				statusValueHold="HOLD"
				statusValueProcessed="DONE"
				statusValueError="ERROR"
			/>
		</Receiver>

example with selectCondition:

		<receiver
				transactionAttribute="Required"
				pollInterval="1"
				transactionTimeout="30">
			<listener name="Transacted, No InProcess"
						className="org.frankframework.jdbc.JdbcTableListener"
						tableName="IBISTEMP"
						statusField="TCHAR"
						timestampField="TTIMESTAMP"
						commentField="TVARCHAR"
						maxCommentLength="200"
						selectCondition="TNUMBER=${jdbc.receivertest.key}2"
						statusValueAvailable="A"
						statusValueProcessed="D"
						statusValueError="E"
						keyField="tkey"/>
		</receiver>