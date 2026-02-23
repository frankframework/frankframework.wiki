# Examples

Example configuration:
``` xml
<FilePipe name="Read issuer"
	 actions="read"
	 fileName="dir/issuer.cer"
	 preserveInput="true"
	 outputType="stream"
	 storeResultInSessionKey="issuer">
	<forward name="success" path="Read CRL" />
</FilePipe>

<FilePipe name="Read CRL"
	 actions="read"
	 fileName="dir/CRL.crl"
	 outputType="stream">
	<forward name="success" path="Transform CRL" />
</FilePipe>

<CrlPipe name="Transform CRL"
	 issuerSessionKey="issuer">
	<forward name="success" path="EXIT" />
</CrlPipe>
```