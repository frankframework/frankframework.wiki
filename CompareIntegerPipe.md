The following is a simple example configuration for using the CompareIntegerPipe:

	<pipe name="CompareValues"
		className="nl.nn.adapterframework.pipes.CompareIntegerPipe"
		sessionKey1="index" sessionKey2="endIndex">
		<forward name="lessthan" path="AppendFile" />
		<forward name="equals" path="AppendTag" />
		<forward name="greaterthan" path="Echo" />
	</pipe>