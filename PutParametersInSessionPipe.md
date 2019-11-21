The following is a simple example configuration for using the PutParametersInSessionPipe:

	<pipe name="InvalidXml"
		className="nl.nn.adapterframework.pipes.PutParametersInSession">
		<param name="errorCode" value="INVALID_XML"/>
		<param name="errorDetailCode" value="XML was invalid"/>
		<forward name="success" path="READY" />
	</pipe>

	<!-- This Pipe sets the errorCode parameters to indicate that an invalid xml error has occured -->