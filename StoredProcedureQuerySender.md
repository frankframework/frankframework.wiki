some examples:

			<SenderPipe name="Call_StoredProcedure" storeResultInSessionKey="output">
				<StoredProcedureQuerySender
					timeout="30"
					datasourceName="jdbc/oracle"
					query="{ call SLB_DAT.GET_POLICY_UPDATED(?) }"
					queryType="other">
					<Param name="RETURN_VALUE" mode="OUTPUT" type="LIST"/>
				</StoredProcedureQuerySender>
				<Forward name="timeout" path="TimeoutError"/>
			</SenderPipe>


			<SenderPipe name="Call StoredProcedure To Count Records">
				<StoredProcedureQuerySender
						query="CALL COUNT_MESSAGES(?, ?)"
						scalar="true"
				>
					<param name="vchar" value="a text" />
					<param name="number" type="INTEGER" mode="output" />
				</StoredProcedureQuerySender>
			</SenderPipe>

			<SenderPipe name="CallUnsubscribeSPC" active="!${stublocal.active}"
				storeResultInSessionKey="CRS_Data">
				<StoredProcedureQuerySender
					datasourceName="jdbc/oracle"
					query="{ ? = call crs.PACK_ESB_SERVICES_2020.F_UNSUBSCRIBE_BO_V2(?) }"
					queryType="OTHER"
					timeout="30">
					<Param name="output" mode="OUTPUT" type="CHARACTER"/>
					<Param name="PC_IN" sessionKey="originalMessage"	styleSheetName="Unsubscribe_1/xsl/PC_IN_XML.xsl">
						<Param name="soapHeader" sessionKey="soapHeader" removeNamespaces="true" type="domdoc"/>
						<Param name="uuid" pattern="{uuid}"/>	
					</Param>		
				</StoredProcedureQuerySender>
				<Forward name="success" path="CheckForSuccess"/>
			</SenderPipe>