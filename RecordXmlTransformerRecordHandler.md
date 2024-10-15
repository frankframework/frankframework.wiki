		<pipe name="i4redifact.txt" className="org.frankframework.batch.StreamTransformerPipe">
			<manager name="rhmBody" className="org.frankframework.batch.FieldPositionRecordHandlerManager" separator="+" fieldNr="1" initial="true">
				<flow recordKey="UNA:" openBlockBeforeLine="UNA_block"/>
				<flow recordKey="UNB" openBlockBeforeLine="UNB_block" recordHandlerRef="rhWriteUNB"/>
				<flow recordKey="UNZ" recordHandlerRef="rhWriteUNZ"/>
				<flow recordKey="UNH" openBlockBeforeLine="UNH_block" recordHandlerRef="rhWriteUNH"/>
				<flow recordKey="UNT" closeBlockBeforeLine="ENT_block" recordHandlerRef="rhWriteUNT"/>
				<flow recordKey="ENT" openBlockBeforeLine="ENT_block" recordHandlerRef="rhWriteENT"/>
				<flow recordKey="LBW" recordHandlerRef="rhWriteLBW"/>
				<flow recordKey="*" />
			</manager>
			<recordHandler name="rhWriteUNB" className="org.frankframework.batch.RecordXmlTransformer" inputSeparator="+" rootTag="UNB" outputFields="recordSoort,filler,filler,geadresseerde,aanmaakDatumTijd,filler,filler,filler,filler,filler,filler,filler,testAanduiding"/>
			<recordHandler name="rhWriteUNZ" className="org.frankframework.batch.RecordXmlTransformer" inputSeparator="+" rootTag="UNZ" outputFields="recordSoort,aantalBerichten,filler"/>
			<recordHandler name="rhWriteUNH" className="org.frankframework.batch.RecordXmlTransformer" inputSeparator="+" rootTag="UNH" outputFields="recordSoort,filler,soortBericht"/>
			<recordHandler name="rhWriteUNT" className="org.frankframework.batch.RecordXmlTransformer" inputSeparator="+" rootTag="UNT" outputFields="recordSoort,aantalSegmenten,soortBericht"/>
			<recordHandler name="rhWriteENT" className="org.frankframework.batch.RecordXmlTransformer" inputSeparator="+" rootTag="ENT" outputFields="recordSoort,entiteit,volgNummer"/>
			<recordHandler name="rhWriteLBW" className="org.frankframework.batch.RecordXmlTransformer" inputSeparator="+" rootTag="LBW" outputFields="recordSoort,label,waarde"/>
			<resultHandler name="ReceiveResultaat_Block" className="org.frankframework.batch.Result2StringWriter" default="true" />
			<forward name="success" path="READY"/>
		</pipe>