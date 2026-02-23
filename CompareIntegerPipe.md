The following is a simple example configuration for using the CompareIntegerPipe:
``` xml
<CompareIntegerPipe name="CompareValues"
               	    sessionKey1="index" 
               	    sessionKey2="endIndex">
	<forward name="lessthan" path="AppendFile" />
	<forward name="equals" path="AppendTag" />
	<forward name="greaterthan" path="Echo" />
</CompareIntegerPipe>
```


You can also compare values by using parameters. This allows you to use a defaultvalue

``` xml
<CompareIntegerPipe name="CompareIntegers">
	<Param name="operand1" sessionKey="retryCount" defaultValue="0"/>
	<Param name="operand2" value="2" />
	<Forward name="lessthan" path="Path followed when Operand 1 is smaller than Operand2"/>
	<Forward name="greaterthan" path="Path followed when Operand 1 is greater than Operand2"/>           
	<Forward name="equals" path="Path followed when Operand 1 is equal to Operand2"/>
</CompareIntegerPipe>
```

Use an integerPipe to increase the  value Operand1
``` xml
<IncreaseIntegerPipe name="IncreaseInteger"
	             sessionKey="retryCount">
	<Forward name="success" path="delayPipe"/>
</IncreaseIntegerPipe>
```