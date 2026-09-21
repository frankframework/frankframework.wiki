		<StreamTransformerPipe
				name="bcb.txt">
				<FieldPositionManager
					name="fundationRecordTypeManager"

					initial="true"
					fieldNr="1"
					separator="|">
					<Flow
						recordKey="81"
						recordHandlerRef="81_transformer"
						resultHandlerRef="81_writer"/>
					<Flow
						recordKey="85"
						recordHandlerRef="85_transformer"
						resultHandlerRef="85_writer"/>
				</FieldPositionManager>
				<RecordTransformerRecordHandler
					name="81_transformer"

					inputSeparator="|"
					recordIdentifyingFields="2">
					<OutputFields
						description="recordsoort"

						value="string(81);"/>
					<OutputFields
						description="journaalpostkop gegevens"

						value="string(001000); indate(2,yyMMdd,0yyyy0MM0dd);"/>
				</RecordTransformerRecordHandler>
				<RecordTransformerRecordHandler
					name="85_transformer"

					inputSeparator="|"
					recordIdentifyingFields="2">
					<OutputFields
						description="recordsoort"

						value="string(85);"/>
					<OutputFields
						description="journaalpostkop gegevens"

						value="string(001095); indate(2,yyMMdd,yyyy0MM0dd);"/>
				</RecordTransformerRecordHandler>
				<Result2StringWriterResultHandler
					name="81_writer"

					onOpenBlock="AA"
					onCloseBlock="ZZ"/>
				<Result2StringWriterResultHandler
					name="85_writer"

					onOpenBlock="AA"
					onCloseBlock="ZZ"/>
				<Forward name="success" path="READY"/>
			</StreamTransformerPipe>