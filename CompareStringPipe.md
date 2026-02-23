The following is a simple example configuration for using the CompareStringPipe:

``` xml
<CompareStringPipe
	name="CheckInputMessage">
	<param name="operand1" value="Test"/>
	<forward name="equals" path="InputEqualsTest"/>
	<forward name="lessthan" path="NotEqual"/>
	<forward name="greaterthan" path="NotEqual"/>
</CompareStringPipe>
```
Param operand1 is compared to the input of the pipe. You can also compare two params to each other(operand1 and operand2).