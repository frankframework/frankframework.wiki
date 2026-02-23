The following is a simple example configuration for using the PutInSessionPipe:

``` xml
<PutInSessionPipe name="SetStartIndex"
	          sessionKey="index" 
	          getInputFromFixedValue="0">
	<forward name="success" path="GetHeapSize" />
</PutInSessionPipe>
```

Omiting the result will lead to the pipeline input being put in a session key

``` xml
<PutInSessionPipe name="put pipeline input in session"
		  sessionKey="intermediateResult">
	<forward name="success" path="GetHeapSize" />
</PutInSessionPipe>
```



Put multiple sessionkeys into the pipeline with parameters. Sessionkey name will be set to the parameter name.
``` xml
<PutInSessionPipe name="MultiplesessionKeys">
	<Param name="Param1" value="test"/>
	<Param name="Param1" value="test2"/>
	<Forward name="success" path="NextPipe"/>
</PutInSessionPipe>
```