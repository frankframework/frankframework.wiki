The following is a simple example configuration for using the ChecksumPipe:

	<pipe 
		name="CRC32"
		className="nl.nn.adapterframework.pipes.ChecksumPipe"
		type="CRC32"
		>
		<forward name="success" path="READY"/>
	</pipe>