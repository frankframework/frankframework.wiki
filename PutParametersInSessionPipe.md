The following is a simple example configuration for using the PutParametersInSessionPipe:

	<PutInSessionPipe name="InvalidXml">
		<Param name="errorCode" value="INVALID_XML"/>
		<Param name="errorDetailCode" value="XML was invalid"/>
		<Forward name="success" path="READY" />
	</PutInSessionPipe>

	<!-- This Pipe sets the errorCode parameters to indicate that an invalid xml error has occured -->