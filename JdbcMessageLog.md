		<Receiver name="PostCaseReceiver" checkForDuplicates="true">
			<ApiListener name="PostCaseListener" 
				method="POST" uriPattern="cases" authenticationMethod="AUTHROLE"
			     authenticationRoles="IbisWebService" consumes="JSON" produces="JSON" headerParams="X-NN-ProcessId,X-NN-RequestId,X-JWT-Assertion" />
			<JdbcMessageLog name="duplicatecheck" slotId="${instance.name}/duplicatecheck/postcase" />
		</Receiver>