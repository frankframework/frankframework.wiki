example

		<receiver name="ImapMail" active="${imapmail.active}">
			<listener
				className="org.frankframework.receivers.ImapListener"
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
				messageType="contents"
			/>
		</receiver>