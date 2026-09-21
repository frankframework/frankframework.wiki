The following is a simple example configuration for using the XmlSwitchPipe:

	<XmlSwitchPipe name="switchMode"
		xpathExpression="request/@mode">
		<Forward name="name" path="iterate_name" />
		<Forward name="chain" path="iterate_chain" />
	</XmlSwitchPipe>


When you need to use an sessionkey as input and you need a default value so the app won't crash (needed after version 7.7):

  ```
<XmlSwitchPipe name="SwitchInsuranceAdministration"
	getInputFromSessionKey="originalMessage"
	preserveInput="true"
	xpathExpression="$switchInsuranceInput/GetCollectionDisbursementAccountInformationRequest/insuranceAdministration"
	notFoundForwardName="UnknownInsuranceAdministration">
	<Forward name="VP" path="GetPartiesOnAgreement_PB"/>
	<Forward name="VB" path="GetPartiesOnAgreement_IBB"/>
	<Forward name="VG" path="GetPartiesOnAgreement_Schade"/>
	<Param name="switchInsuranceInput" sessionKey="originalMessage" defaultValue="&lt;dummy/&gt;" type="domdoc"/>
 </XmlSwitchPipe>

Example with a param as input
<pre>
&lt;XmlSwitchPipe name=&quot;SetAdapterExitCode&quot; preserveInput=&quot;true&quot; xpathExpression=&quot;$ResultCode&quot; notFoundForwardName=&quot;NoCodeFound&quot;&gt;
	&lt;Param name=&quot;ResultCode&quot; sessionKey=&quot;ResultCode&quot; /&gt;
	&lt;Forward name=&quot;304&quot; path=&quot;ServerError&quot; /&gt;
	&lt;Forward name=&quot;400&quot; path=&quot;BadRequest&quot; /&gt;
	&lt;Forward name=&quot;401&quot; path=&quot;ServerError&quot; /&gt;
	&lt;Forward name=&quot;404&quot; path=&quot;NotFound&quot; /&gt;
	&lt;Forward name=&quot;412&quot; path=&quot;ServerError&quot; /&gt;
	&lt;Forward name=&quot;500&quot; path=&quot;ServerError&quot; /&gt;
	&lt;Forward name=&quot;504&quot; path=&quot;TimeOut&quot; /&gt;
	&lt;Forward name=&quot;200&quot; path=&quot;EXIT&quot; /&gt;
	&lt;Forward name=&quot;NoCodeFound&quot; path=&quot;EXIT&quot; /&gt;
&lt;/XmlSwitchPipe&gt;
</pre>


