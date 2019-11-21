	<pipe
		name="HelloWorld"
		className="nl.nn.adapterframework.pipes.FixedResult"
		returnString="Hello World"
		>
		<forward name="success" path="EXIT"/>
	</pipe>