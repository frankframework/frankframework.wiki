Access a samba share


<pre>	
<Samba2Pipe name="Samba2Pipe"
	action="write"
	authType="NTLM"
	username="test"
	password="test"
	domain="localhost"
	share="in" >
	<forward name="success" path="EXIT"/>
</Samba2Pipe>'

</pre>	

