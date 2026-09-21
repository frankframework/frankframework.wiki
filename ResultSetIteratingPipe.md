Iterates over each row returned by the query

    <ResultSetIteratingPipe name="Select log records"
					jmsRealm="jdbc"
					query="SELECT * FROM LOGSTORE WHERE STATUS=0 AND MESSAGE IS NOT NULL">
				<IbisLocalSender javaListener="Merger_WriteAuditFile_ForEachLogEntry"/>

     <Forward name="success" path="EXIT"/>
    </ResultSetIteratingPipe>