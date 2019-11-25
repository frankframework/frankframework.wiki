The following is a simple example configuration for using the HttpSender:

	<pipe name="LocalHttp">
		<sender className="nl.nn.adapterframework.http.HttpSender"
			methodType="POST"
			url="${web.protocol}://${web.host}:${web.port}${web.contextpath}/HttpListener?service=LocalHttpListener"
			inputMessageParam="request" />
		<forward name="success" path="EXIT" />
	</pipe>