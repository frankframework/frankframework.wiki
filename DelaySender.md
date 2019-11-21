The following is a simple example configuration for using the DelaySender:

	<pipe name="Delay" >
		<sender className="nl.nn.adapterframework.senders.DelaySender" delayTime="500" />
		<forward name="success" path="READY"/>
	</pipe>