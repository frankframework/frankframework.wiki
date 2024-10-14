
			<pipe name="Query" elementXPathExpression="manageDatabaseREQ/*" ignoreExceptions="true">
				<XmlQuerySender
					datasourceName="jdbc/ibis4adn7" />
				<forward name="success" path="ManageDatabaseRLY" />
			</pipe>