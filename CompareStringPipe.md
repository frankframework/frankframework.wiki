The following is a simple example configuration for using the CompareStringPipe:

	<pipe
		name="CheckInputMessage"
		className="nl.nn.adapterframework.pipes.CompareStringPipe"
		>
		<param name="operand1" value="Test"/>
		<forward name="equals" path="InputEqualsTest"/>
		<forward name="lessthan" path="NotEqual"/>
		<forward name="greaterthan" path="NotEqual"/>
	</pipe>

Param operand1 is compared to the input of the pipe. You can also compare two params to each other(operand1 and operand2).