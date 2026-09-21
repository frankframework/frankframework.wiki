		<StreamTransformerPipe name="i4redifact.txt">
			<FieldPositionManager name="rhmBody"  separator="+" fieldNr="1" initial="true">
				<Flow recordKey="UNA:" openBlockBeforeLine="UNA_block"/>
				<Flow recordKey="UNB" openBlockBeforeLine="UNB_block" recordHandlerRef="rhWriteUNB"/>
				<Flow recordKey="UNZ" recordHandlerRef="rhWriteUNZ"/>
				<Flow recordKey="UNH" openBlockBeforeLine="UNH_block" recordHandlerRef="rhWriteUNH"/>
				<Flow recordKey="UNT" closeBlockBeforeLine="ENT_block" recordHandlerRef="rhWriteUNT"/>
				<Flow recordKey="ENT" openBlockBeforeLine="ENT_block" recordHandlerRef="rhWriteENT"/>
				<Flow recordKey="LBW" recordHandlerRef="rhWriteLBW"/>
				<Flow recordKey="*" />
			</FieldPositionManager>
			<RecordXmlTransformerRecordHandler name="rhWriteUNB"  inputSeparator="+" rootTag="UNB" outputFields="recordSoort,filler,filler,geadresseerde,aanmaakDatumTijd,filler,filler,filler,filler,filler,filler,filler,testAanduiding"/>
			<RecordXmlTransformerRecordHandler name="rhWriteUNZ"  inputSeparator="+" rootTag="UNZ" outputFields="recordSoort,aantalBerichten,filler"/>
			<RecordXmlTransformerRecordHandler name="rhWriteUNH"  inputSeparator="+" rootTag="UNH" outputFields="recordSoort,filler,soortBericht"/>
			<RecordXmlTransformerRecordHandler name="rhWriteUNT"  inputSeparator="+" rootTag="UNT" outputFields="recordSoort,aantalSegmenten,soortBericht"/>
			<RecordXmlTransformerRecordHandler name="rhWriteENT"  inputSeparator="+" rootTag="ENT" outputFields="recordSoort,entiteit,volgNummer"/>
			<RecordXmlTransformerRecordHandler name="rhWriteLBW"  inputSeparator="+" rootTag="LBW" outputFields="recordSoort,label,waarde"/>
			<Result2StringWriterResultHandler name="ReceiveResultaat_Block"  default="true"/>
			<Forward name="success" path="READY"/>
		</StreamTransformerPipe>