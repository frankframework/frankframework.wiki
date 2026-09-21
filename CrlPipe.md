# Examples

Example configuration:
``` xml
<FilePipe name="Read issuer"
	 actions="read"
	 fileName="dir/issuer.cer"
	 preserveInput="true"
	 outputType="stream"
	 storeResultInSessionKey="issuer">
	<Forward name="success" path="Read CRL" />
</FilePipe>

<FilePipe name="Read CRL"
	 actions="read"
	 fileName="dir/CRL.crl"
	 outputType="stream">
	<Forward name="success" path="Transform CRL" />
</FilePipe>

<CrlPipe name="Transform CRL"
	 issuerSessionKey="issuer">
	<Forward name="success" path="EXIT" />
</CrlPipe>
```