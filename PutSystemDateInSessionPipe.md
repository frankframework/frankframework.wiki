The following is a simple example configuration for using the PutSystemDateInSessionPipe:

	<PutSystemDateInSessionPipe
		name="Generate timestamp"

		sessionKey="timestamp"
		dateFormat="yyyyMMdd HH:mm:ss">
		<Forward name="success" path="NextPipe"/>
	</PutSystemDateInSessionPipe>