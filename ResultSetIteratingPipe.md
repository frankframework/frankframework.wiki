Iterates over each row returned by the query

    <pipe name="Select log records" className="nl.nn.adapterframework.jdbc.ResultSetIteratingPipe"
					jmsRealm="jdbc"
					query="SELECT * FROM LOGSTORE WHERE STATUS=0 AND MESSAGE IS NOT NULL"> 
				<sender javaListener="Merger_WriteAuditFile_ForEachLogEntry" className="nl.nn.adapterframework.senders.IbisLocalSender" />

     <forward name="success" path="EXIT"/>
    </pipe>