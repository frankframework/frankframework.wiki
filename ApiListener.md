get:

		<Receiver>
			<ApiListener name="DispatchAPI"
				uriPattern="DispatchAPI/1"
				produces="DETECT"
				headerParams="SOAPAction,Accept,Accept-Charset,Accept-Encoding,Content-Type,Cookie,Pragma,Authorization,x-api-resource,x-http-method"/>
		</Receiver>

post:
			<ApiListener name="GetContractDetails"
				uriPattern="/GetContractDetails"
				method="POST"
				headerParams="SOAPAction,Accept,Accept-Charset,Accept-Encoding,Content-Type,Cookie,Pragma,X-NN-ProcessId,X-NN-RequestId,Authorization"
			/>