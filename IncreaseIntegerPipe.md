The following is a simple example configuration for using the IncreaseIntegerPipe:

	<pipe name="IncrementIndex"
		className="nl.nn.adapterframework.pipes.IncreaseIntegerPipe"
		sessionKey="index">
		<forward name="success" path="CompareValues" />
	</pipe>