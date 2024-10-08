The following is a simple example configuration for using the GetPrincipalPipe:

<pre>	
<GetPrincipalPipe
	name="FindPrincipal">
	<forward
		name="success" path="NextPipe" />
</GetPrincipalPipe>
</pre>