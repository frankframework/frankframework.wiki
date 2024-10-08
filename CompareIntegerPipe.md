The following is a simple example configuration for using the CompareIntegerPipe:

	<pipe name="CompareValues"
		className="nl.nn.adapterframework.pipes.CompareIntegerPipe"
		sessionKey1="index" sessionKey2="endIndex">
		<forward name="lessthan" path="AppendFile" />
		<forward name="equals" path="AppendTag" />
		<forward name="greaterthan" path="Echo" />
	</pipe>

You can also compare values by using parameters. This allows you to use a defaultvalue

<pre>
			
			&lt;CompareIntegerPipe name=&quot;CompareIntegers&quot;&gt;
				&lt;Param name=&quot;operand1&quot; sessionKey=&quot;retryCount&quot; defaultValue=&quot;0&quot;/&gt;
				&lt;Param name=&quot;operand2&quot; value=&quot;2&quot; /&gt;
				&lt;Forward name=&quot;lessthan&quot; path=&quot;Path followed when Operand 1 is smaller than Operand2&quot;/&gt;
				&lt;Forward name=&quot;greaterthan&quot; path=&quot;Path followed when Operand 1 is greater than Operand2&quot;/&gt;           
				&lt;Forward name=&quot;equals&quot; path=&quot;Path followed when Operand 1 is equal to Operand2&quot;/&gt;
			&lt;/CompareIntegerPipe&gt;

</pre>

Use an integerPipe to increase the  value Operand1
<pre>
			&lt;IncreaseIntegerPipe name=&quot;IncreaseInteger&quot;
				sessionKey=&quot;retryCount&quot;&gt;
				&lt;Forward name=&quot;success&quot; path=&quot;delayPipe&quot;/&gt;
			&lt;/IncreaseIntegerPipe&gt;
</pre>