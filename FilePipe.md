The following is a simple example configuration for using the FilePipe:

	<pipe name="CreateFile" 
		className="nl.nn.adapterframework.pipes.FilePipe"
		actions="create"
		directory="${log.dir}"
		fileName="input.xml">
		<forward name="success" path="WriteFile" />
	</pipe>