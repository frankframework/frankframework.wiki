example

		<Receiver name="ImapMail" active="${imapmail.active}">
			<ImapListener

				host="${imapmail.host}"
				port="${imapmail.port}"
				authAlias="${imapmail.authAlias}"
				username="${imapmail.username}"
				password="${imapmail.password}"
				baseFolder="${imapmail.baseFolder}"
				inputFolder="${imapmail.inputFolder}"
				inProcessFolder="${imapmail.inProcessFolder}"
				processedFolder="${imapmail.processedFolder}"
				errorFolder="${imapmail.errorFolder}"
				logFolder="${imapmail.logFolder}"
				createFolders="true"
				disableMessageBrowsers="${imapmail.disableMessageBrowsers}"
				messageType="contents"/>
		</Receiver>