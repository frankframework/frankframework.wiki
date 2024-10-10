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


