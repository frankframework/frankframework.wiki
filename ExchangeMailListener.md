# Examples
listener:

		<Receiver name="ExchangeMail" active="${exchangemail.active}">
			<ExchangeMailListener
				url="${exchangemail.url}"
				mailAddress="${exchangemail.mailAddress}"
				authAlias="${exchangemail.authAlias}"
				username="${exchangemail.username}"
				password="${exchangemail.password}"
				clientId="${exchangemail.client_id}"
				clientSecret="${exchangemail.client_secret}"
				tenantId="${exchangemail.tenant_id}"
				truststore="${exchangemail.truststore}"
				baseFolder="${exchangemail.baseFolder}"
				inputFolder="${exchangemail.inputFolder}"
				inProcessFolder="${exchangemail.inProcessFolder}"
				processedFolder="${exchangemail.processedFolder}"
				errorFolder="${exchangemail.errorFolder}"
				logFolder="${exchangemail.logFolder}"
				createFolders="true"
				disableMessageBrowsers="${exchangemail.disableMessageBrowsers}"
				messageType="contents"
			/>
		</Receiver>

example:
```
   <email>
      <recipients>
         <recipient type="to">***@nn.nl</recipient>
         <recipient type="cc">***@nn.nl</recipient>
      </recipients>
      <from>***@nn.nl</from>
      <subject>this is the subject</subject>
      <headers>
         <header name="prop1">value of first header property</header>
         <header name="prop2">value of second header property</header>
      </headers>
      <dateTimeSent>2015-11-18T11:40:19.000+0100</dateTimeSent>
      <dateTimeReceived>2015-11-18T11:41:04.000+0100</dateTimeReceived>
   </email>
```