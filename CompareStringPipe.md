The following is a simple example configuration for using the CompareStringPipe:

``` xml
<CompareStringPipe
	name="CheckInputMessage">
	<Param name="operand1" value="Test"/>
	<Forward name="equals" path="InputEqualsTest"/>
	<Forward name="lessthan" path="NotEqual"/>
	<Forward name="greaterthan" path="NotEqual"/>
</CompareStringPipe>
```
Param operand1 is compared to the input of the pipe. You can also compare two params to each other(operand1 and operand2).