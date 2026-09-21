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

		<Receiver
				transactionAttribute="Required"
				pollInterval="1"
				transactionTimeout="30">
			<JdbcTableListener name="Transacted, No InProcess"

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
		</Receiver>