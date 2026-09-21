The following is a simple example configuration for using the WebServiceSender:

	<SenderPipe
		name="Send2WS">
		<WebServiceSender
			serviceNamespace="urn:ws"
			url="${web.protocol}://${web.host}:${web.port}${web.contextpath}/servlet/rpcrouter"
			namespaceDefs="ns1=${web.protocol}://www.ing.com/namespace1 ns2=${web.protocol}://www.ing.com/namespace2"
			soap="false"
			allowSelfSignedCertificates="true" verifyHostname="false"/>
		<Forward name="success" path="EXIT" />
	</SenderPipe>