	<pipe
		name="CheckInputMessage"
		className="nl.nn.adapterframework.pipes.CompareStringPipe"
		>
		<param name="operand1" value="Test"/>
		<forward name="equals" path="InputEqualsTest"/>
		<forward name="lessthan" path="NotEqual"/>
		<forward name="greaterthan" path="NotEqual"/>
	</pipe>