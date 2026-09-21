
			<Pipe name="Query" elementXPathExpression="manageDatabaseREQ/*" ignoreExceptions="true">
				<XmlQuerySender
					datasourceName="jdbc/ibis4adn7" />
				<Forward name="success" path="ManageDatabaseRLY" />
			</Pipe>