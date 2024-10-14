Writes the result rows to a file:	
	
                        <SenderPipe
				name="selectRecordIds">
				<ResultSet2FileSender
					filenameSessionKey="fileName" lockRows="true"
					maxRecordsSessionKey="maxRecords"
					query="SELECT TCLOB, TTIMESTAMP, TCHAR, TKEY FROM IBISTEMP WHERE TTIMESTAMP IS NULL ORDER BY TCHAR, TKEY"
					statusFieldType="timestamp" />
				<forward name="success" path="readFile" />
			</SenderPipe>
