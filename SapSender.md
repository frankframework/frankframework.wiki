SapSender:

			<SapSender name="sapSender">
				<sender functionName="RFC_GET_SYSTEM_INFO" sapSystemName="default" />
			</SapSender>

saps systems need to be defined:

	<SapSystems>
		<SapSystem
			name="default"
			host="${sap.host}"
			mandant="${sap.mandant}"
			systemnr="${sap.systemnr}"
			maxConnections="${sap.maxConnections}"
			authAlias="sapuser"
			language="NL"
			unicode="true"
			traceLevel="${sap.traceLevel}"
			group="${sap.group}"
			r3name="${sap.r3name}"
			msservOffset="${sap.msservOffset}"
			sncEnabled="${sap.snc.enabled}"
			sncLibrary="${sap.snc.libraryPath}"
			sncQop="${sap.snc.qop}"
			myName="${sap.snc.myName}"
			partnerName="${sap.snc.partnerName}"/>
		<SapSystem
			name="twee"
			host="${sap.host}"
			mandant="${sap.mandant}"
			systemnr="${sap.systemnr}"
			maxConnections="${sap.maxConnections}"
			authAlias="sapuser"
			language="NL"
			unicode="true"
			traceLevel="${sap.traceLevel}"
			group="${sap.group}"
			r3name="${sap.r3name}"
			msservOffset="${sap.msservOffset}"
			sncEnabled="${sap.snc.enabled}"
			sncLibrary="${sap.snc.libraryPath}"
			sncQop="${sap.snc.qop}"
			myName="${sap.snc.myName}"
			partnerName="${sap.snc.partnerName}"/>
	</SapSystems>
    <SapSystems>

https://frankdoc.frankframework.org/#/All/SapSystem

