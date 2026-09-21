The following is a simple example configuration for using the FilePipe:

	<LocalFileSystemPipe name="CreateFile"

		actions="create"
		directory="${log.dir}"
		fileName="input.xml">
		<Forward name="success" path="WriteFile" />
	</LocalFileSystemPipe>