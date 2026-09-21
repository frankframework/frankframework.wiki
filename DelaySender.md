The following is a simple example configuration for using the DelaySender:

	<Pipe name="Delay" >
		<DelaySender  delayTime="500"/>
		<Forward name="success" path="READY"/>
	</Pipe>