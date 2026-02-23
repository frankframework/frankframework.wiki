The following is a simple example configuration for using the IncreaseIntegerPipe:

``` xml
<IncreaseIntegerPipe name="IncrementIndex"
	             sessionKey="index">
	<Forward name="success" path="CompareValues"/>
</IncreaseIntegerPipe>
```