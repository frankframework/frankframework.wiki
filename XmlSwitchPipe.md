The following is a simple example configuration for using the XmlSwitchPipe:

	<pipe name="switchMode" className="nl.nn.adapterframework.pipes.XmlSwitch"
		xpathExpression="request/@mode">
		<forward name="name" path="iterate_name" />
		<forward name="chain" path="iterate_chain" />
	</pipe>


When you need to use an sessionkey as input and you need a default value so the app won't crash (needed after version 7.7):

  ```
<pipe name="SwitchInsuranceAdministration" className="nl.nn.adapterframework.pipes.XmlSwitch" 
	getInputFromSessionKey="originalMessage"
	preserveInput="true"
	xpathExpression="$switchInsuranceInput/GetCollectionDisbursementAccountInformationRequest/insuranceAdministration" 
	notFoundForwardName="UnknownInsuranceAdministration">
	<forward name="VP" path="GetPartiesOnAgreement_PB"/>
	<forward name="VB" path="GetPartiesOnAgreement_IBB"/>
	<forward name="VG" path="GetPartiesOnAgreement_Schade"/>
	<param name="switchInsuranceInput" sessionKey="originalMessage" defaultValue="&lt;dummy/&gt;" type="domdoc"/>
 </pipe>




