			<pipe
				name="bcb.txt"
				className="org.frankframework.batch.StreamTransformerPipe">
				<manager
					name="fundationRecordTypeManager"
					className="org.frankframework.batch.FieldPositionRecordHandlerManager"
					initial="true"
					fieldNr="1"
					separator="|">
					<flow
						recordKey="81"
						recordHandlerRef="81_transformer"
						resultHandlerRef="81_writer"/>
					<flow
						recordKey="85"
						recordHandlerRef="85_transformer"
						resultHandlerRef="85_writer"/>
				</manager>
				

<recordHandler
					name="81_transformer"
					className="org.frankframework.batch.RecordTransformer"
					inputSeparator="|"
					recordIdentifyingFields="2">
					<child
						description="recordsoort"
						className="org.frankframework.batch.OutputfieldsPart"
						value="string(81);"/>
					<child
						description="journaalpostkop gegevens"
						className="org.frankframework.batch.OutputfieldsPart"
						value="string(001000); indate(2,yyMMdd,0yyyy0MM0dd);"/>
				</recordHandler>
				<recordHandler
					name="85_transformer"
					className="org.frankframework.batch.RecordTransformer"
					inputSeparator="|"
					recordIdentifyingFields="2">
					<child
						description="recordsoort"
						className="org.frankframework.batch.OutputfieldsPart"
						value="string(85);"/>
					<child
						description="journaalpostkop gegevens"
						className="org.frankframework.batch.OutputfieldsPart"
						value="string(001095); indate(2,yyMMdd,yyyy0MM0dd);"/>
				</recordHandler>
				<resultHandler
					name="81_writer"
					className="org.frankframework.batch.Result2StringWriter"
					onOpenBlock="AA"
					onCloseBlock="ZZ"/>
				<resultHandler
					name="85_writer"
					className="org.frankframework.batch.Result2StringWriter"
					onOpenBlock="AA"
					onCloseBlock="ZZ"/>
				<forward name="success" path="READY"/>
			</pipe>

see attached files for input/output
